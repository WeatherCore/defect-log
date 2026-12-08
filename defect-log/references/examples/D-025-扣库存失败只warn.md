# D-025 · `handleOrder` 扣库存失败只 warn：产生无库存的"正常"订单，且无任何补偿

| 项 | 值 |
|---|---|
| **严重度** | 🔴 致命（订单与库存永久不一致，且无法自动发现） |
| **类型** | 真 bug（能复现的错逻辑） |
| **状态** | ⬜ 待修 |
| **发现时间** | 2026-12-03 |
| **位置** | `src/main/java/com/hmdp/listener/SeckillVoucherListener.java:111-132` |
| **修复成本** | 低~中（方案 A 约 5 行，方案 B 约 20 行） |

---

## 一、一句话描述

消费端扣库存失败时，代码只打一行 `warn` 日志，**不抛异常、不改订单状态、不回滚 Redis**，然后当作处理成功 `ACK` 掉。结果是：**订单落库且状态是正常的「未支付」，但数据库库存一条都没扣**——Redis 库存还是虚的，能继续抢。

---

## 二、代码事实

`SeckillVoucherListener.java:109-132`：

```java
// 防超卖最后防线：条件更新 stock = stock-1 WHERE voucher_id=? AND stock>0
boolean success = seckillVoucherService.update()
        .setSql("stock = stock - 1")
        .eq("voucher_id", voucherId)
        .gt("stock", 0)          // ← 库存为 0 时影响行数为 0，update() 返回 false
        .update();

if (!success) {
    // ❌ 只打日志，什么都不做
    log.warn("库存扣减失败，可能已无库存，voucherId: {}", voucherId);
    // 注释说："订单保留、消息照常 ACK，运营能通过日志发现异常，运营手动补库存即可"
}
return false;   // ← 外层认为是"真实落库成功" → basicAck
```

---

## 三、实测后果（仿真跑出来的）

### 场景 1：DB 库存 0，Redis 库存 99（运营手动改过库）

```
处理前：MySQL 库存 = 0，Redis 库存 = 99，订单表 = 0 行
   [WARN] 库存扣减失败，可能已无库存，voucherId: 11
   [继续执行] return false → 外层 ACK

处理后：MySQL 库存 = 0，Redis 库存 = 99
   订单表：order 9002 user=7 voucher=11 status=1   ← 订单落库了！
```

**问题链**：

| # | 结果 | 危害 |
|---|---|---|
| 1 | 订单已落库，`status=1`（未支付） | **用户能看到"抢到了"** |
| 2 | DB 库存没扣（还是 0） | 数据库账不平 |
| 3 | Redis 库存还是 99 | **还能再抢 99 次** |
| 4 | 后续 99 次走同一个 warn 分支 | **99 个无库存订单** |

### 场景 2：最坏情况（DB 0，Redis 预热成 1000）

```
3 次抢购 → 3 个订单（status=1），DB 库存 0，Redis 库存 997
还能再抢 997 次
没有任何机制能发现这个差距（除非人肉对数）
```

**1000 次抢购 = 1000 个无库存订单，全部状态正常。**

### 场景 3：为什么"抛异常"也不行（代码注释的分析）

代码注释里给了对比表：

```
抛异常   → 订单丢失，用户投诉
只 warn  → 库存虚高，可人工修正
```

**抛异常的问题**：

```
→ transactionTemplate 捕获 → 回滚整个事务
→ 订单 INSERT 被回滚（用户查不到订单）
→ 消息走 catch → NACK → 转 QD → QD 再失败 → 丢弃
→ 用户看到"抢到了"但订单消失
→ Redis 库存已扣，但 DB 没订单 → 库存净损失 1
```

**所以两个选择都坏**——但这个二分法**漏掉了第三个选项**（见方案 A）。

---

## 四、根因：三个"没做"

### 4.1 没标记订单状态

```
=== 代码里有没有给订单 status 赋值 ===
  → 只有 LoginInterceptor.setStatus(401)，与订单无关
```

**全项目没有任何 `order.setStatus(...)`**。`status` 全靠数据库默认值 `1`（未支付）。

**所以无法区分**：
- 正常订单，等待支付
- 库存没扣的异常订单

### 4.2 没补偿 Redis

```
=== 有没有补偿 Redis 的代码（INCR 回去 / SREM 名单）===
  → 零命中：没有任何补偿逻辑
```

**双向不一致**：

| | DB | Redis |
|---|---|---|
| 库存 | **多 1**（没扣） | **少 1**（Lua 扣了） |
| 名单 | 无记录 | **有该用户**（永久挡住他） |

**该用户想重新抢也会被 `SISMEMBER` 挡回 `return 2`。**

### 4.3 没让运营"能发现"

注释说"运营能通过日志发现异常"——**但日志里只有 `voucherId`，没有订单号、没有用户 id**：

```java
log.warn("库存扣减失败，可能已无库存，voucherId: {}", voucherId);
//      ↑ 不知道是哪个订单、哪个用户
```

**运营拿到这条日志也没法定位要修哪一单。**

---

## 五、修复方案

### 方案 A：标记订单异常状态（最小改动，先止血）

**思路**：扣库存失败时，不抛异常，但把订单状态改成特殊值。

```java
boolean success = seckillVoucherService.update()
        .setSql("stock = stock - 1")
        .eq("voucher_id", voucherId).gt("stock", 0)
        .update();

if (!success) {
    // 把订单标记为异常，而不是留在"正常未支付"
    voucherOrderService.update()
            .set("status", 9)                          // 9 = 库存异常
            .eq("id", voucherOrder.getId())
            .update();

    log.error("库存扣减失败已标记异常，orderId={}, userId={}, voucherId={}",
            voucherOrder.getId(), voucherOrder.getUserId(), voucherId);
}
return false;
```

**需改表注释**：

```sql
`status` tinyint(1) NOT NULL DEFAULT 1
  COMMENT '订单状态，1未支付 2已支付 3已核销 4已取消 5退款中 6已退款 9库存异常'
```

**好处**：
- 改动 6 行
- **用户不会看到一个"正常"的假订单**（前端可对 `status=9` 显示"处理中/失败"）
- 运营一条 SQL 能查全部异常：`SELECT * FROM tb_voucher_order WHERE status = 9`
- 日志带上了 `orderId` 和 `userId`，可定位

**坏处**：仍需人工处理，但**至少能被发现、能定位**。

### 方案 B：标记异常 + 补偿 Redis（推荐，根治）

**思路**：在方案 A 基础上，把 Redis 也恢复到一致状态。

```java
if (!success) {
    // ① 订单标记异常
    voucherOrderService.update()
            .set("status", 9)
            .eq("id", voucherOrder.getId())
            .update();

    try {
        // ② 补偿 Redis 库存：把 Lua 扣掉的 -1 加回来
        stringRedisTemplate.opsForValue()
                .increment(RedisConstants.SECKILL_STOCK_KEY + voucherId);

        // ③ 补偿名单：移除该用户，让他还能再抢
        stringRedisTemplate.opsForSet()
                .remove(RedisConstants.SECKILL_ORDER_KEY + voucherId,
                        voucherOrder.getUserId().toString());

        log.error("库存扣减失败，已补偿 Redis，orderId={}, userId={}, voucherId={}",
                voucherOrder.getId(), voucherOrder.getUserId(), voucherId);
    } catch (Exception e) {
        // 补偿本身失败：记录严重告警，需要人工介入
        log.error("⚠ Redis 补偿失败！需要人工处理 orderId={}, voucherId={}",
                voucherOrder.getId(), voucherId, e);
    }
}
return false;
```

**⚠ 前提**：`RedisConstants.SECKILL_ORDER_KEY` **不存在**（D-022）。必须先补：

```java
public static final String SECKILL_ORDER_KEY = "seckill:order:";
```

**好处**：
- **Redis 与 DB 恢复一致**：库存加回去、名单移除
- 用户可以重新抢（名单里没他了）
- 错误不累积

**坏处**：
- 补偿本身也可能失败（Redis 挂了）→ 需要再兜一层（代码已加 try-catch）
- **严格说这不是事务**，只是尽力而为

### 方案 C：改同步落库（架构改动，最彻底）

**思路**：不走 MQ，在用户请求线程里同步完成 DB 操作。

```java
// VoucherOrderServiceImpl（改造后）
public Result seckillVoucher(Long voucherId) {
    // 1. Lua 校验（不变）
    Long result = execute(SECKILL_SCRIPT, ...);

    // 2. 同步落库（不再发 MQ）
    try {
        transactionTemplate.execute(status -> {
            voucherOrderService.save(order);
            boolean ok = seckillVoucherService.update()...;
            if (!ok) throw new RuntimeException("库存不足");   // 抛异常回滚
            return null;
        });
        return Result.ok(orderId);
    } catch (Exception e) {
        // 3. 失败则补偿 Redis
        compensateRedis(voucherId, userId);
        return Result.fail("抢购失败，请重试");
    }
}
```

**好处**：
- 用户立即知道结果，不会有"抢到了但订单消失"
- 数据一致性最强
- 不需要 MQ、不需要死信队列

**坏处**：
- **失去削峰能力**——正是引入 MQ 的目的
- 峰值时数据库压力回到原始状态

**适用判断**：**这个项目本质是教学，QPS 从来上不去**。如果目标是"能跑对"，方案 C 其实最实在；如果目标是"讲清削峰"，方案 B 更合适。

### 方案 D：加对账任务（兜底，配合任意方案）

```java
@Scheduled(fixedDelay = 60_000)
public void reconcile() {
    // 对比每个秒杀券的 DB 库存 vs Redis 库存
    // 差异超过阈值 → 告警 或 自动修正
}
```

**好处**：能发现所有历史遗留的不一致。
**坏处**：实现复杂，且是"事后补救"不是"事前预防"。

---

## 六、四方案对比

| 维度 | A 标记异常 | B 标记+补偿 | C 同步落库 | D 对账任务 |
|---|---|---|---|---|
| 改动量 | **6 行** | ~20 行 | **大重构** | ~50 行 |
| 消除"假订单" | ✅ | ✅ | ✅ | ❌ |
| 数据最终一致 | ⚠️ 需人工 | ✅ | ✅ | ✅（延迟） |
| 保留削峰 | ✅ | ✅ | ❌ | ✅ |
| 依赖 D-022 | ❌ | ✅ 需要常量 | ❌ | ❌ |
| 推荐度 | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |

**建议**：**A + B 一起做**（约 20 行）。先补 D-022 的常量，再实现 B。

---

## 七、顺便修掉两个小问题

### 问题 1：日志缺关键字段

```java
// 现在
log.warn("库存扣减失败，可能已无库存，voucherId: {}", voucherId);

// 改进
log.error("库存扣减失败，orderId={}, userId={}, voucherId={}",
        voucherOrder.getId(), voucherOrder.getUserId(), voucherId);
```

**加 `orderId` 和 `userId` 才能定位要修哪一单。**

### 问题 2：注释里的"两害相权"分析不完整

```java
// 原注释
// 两种坏结果对比：
//   抛异常 → 订单丢失，用户投诉
//   只 warn → 库存虚高，可人工修正
```

**应补第三行**：

```java
// 三种选择对比：
//   抛异常     → 订单丢失（用户投诉）+ Redis 库存净损失
//   只 warn     → 订单正常但无库存（用户拿到假单）
//   标记异常   → 订单可见但标记失败（用户知道真实情况）✅
```

---

## 八、修复检查清单

- [ ] **先补 D-022 的常量** `RedisConstants.SECKILL_ORDER_KEY`
- [ ] 数据库 `status` 注释加 `9=库存异常`
- [ ] `!success` 分支：改成 `update().set("status", 9)`
- [ ] `!success` 分支：补偿 Redis 库存（`increment`）
- [ ] `!success` 分支：补偿 Redis 名单（`opsForSet().remove`）
- [ ] 日志加 `orderId` / `userId`
- [ ] 补偿逻辑包 try-catch，失败打 `error`
- [ ] 前端对 `status=9` 显示"处理中"
- [ ] 加一个运营查询接口：`SELECT * FROM tb_voucher_order WHERE status = 9`

---

## 九、面试怎么讲

> 消费端扣库存用的是"条件更新" `WHERE stock > 0`，如果影响行数是 0 说明库存不足。但代码只打了一条 warn 日志就当作成功 ACK 了——**订单已经落库且状态是正常的「未支付」，只是库存没扣**。
>
> 我实测过：DB 库存 0、Redis 预热成 1000 的情况下，3 次抢购产生 3 个状态正常的订单，Redis 还能再抢 997 次，没有任何机制会发现。
>
> 代码注释里给了"抛异常还是只 warn"的两害相权，但漏了第三个选项：**把订单状态标记为异常**。配合补偿 Redis（库存加回去、名单移除），能做到既不丢订单、也不产生虚假库存。当然前提是先把 `seckill:order` 的 key 常量补上——现在 Java 侧根本没有这个常量。

---

## 十、延伸阅读

- **关联缺陷**：[D-022](./D-022-seckill-order无常量.md)（补偿逻辑依赖的常量缺失）、[D-026](./D-026-QD队列无DLX.md)（消费失败后消息去哪）、[D-009](./D-009-缺唯一索引.md)（一人多单的 DB 兜底）
- **相关文件**：[SeckillVoucherListener.java](../../src/main/java/com/hmdp/listener/SeckillVoucherListener.java)
- **概念背景**：MQ 至少一次投递、幂等消费、补偿事务（Saga）、最终一致性、`status` 状态机
