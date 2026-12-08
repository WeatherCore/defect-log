# D-002 · `update` 在事务内删缓存，产生脏缓存窗口

| 项 | 值 |
|---|---|
| **严重度** | 🟡 中等（不报错，但缓存会脏 30 分钟） |
| **类型** | 真 bug（能复现的错逻辑） |
| **状态** | ⬜ 待修 |
| **发现时间** | 2026-12-01（通读 `ShopServiceImpl#update` 时） |
| **影响范围** | 所有 `PUT /shop` 更新后立即发生的并发读 |
| **修复成本** | 低（加 6 行 `TransactionSynchronization`） |

---

## 一、一句话描述

`@Transactional` 的事务提交发生在**方法返回之后**，但 `delete(cache)` 写在方法体里。于是「缓存已删、事务未提交」这个窗口里，并发读会读到**旧库值**并写回缓存——而逻辑过期的 key 永不过期，这份脏数据要活 30 分钟。

---

## 二、代码事实

### 2.1 完整方法

`src/main/java/com/hmdp/service/impl/ShopServiceImpl.java:98-126`

```java
@Override
@Transactional                                    // ← 事务边界
public Result update(Shop shop) {
    Long id = shop.getId();
    if (id == null) {
        return Result.fail("店铺id不能为空");
    }

    // 1.先修改数据库
    updateById(shop);                             // ← ① SQL 执行，但【未提交】

    // 2.删除缓存
    stringRedisTemplate.delete(CACHE_SHOP_KEY + id);  // ← ② 删缓存，此时事务还没提交！

    return Result.ok();                           // ← ③ 方法返回 → 事务才提交
}
```

### 2.2 关键注释（这段注释是错的）

`ShopServiceImpl.java:119` 原文：

```java
// [事务注] @Transactional 只保证 DB 更新回滚；删缓存失败会留旧缓存，
// 依赖 TTL/下次写覆盖兜底——Cache Aside 的已知边界
```

**这句回避了真问题**：问题不是「删缓存失败」，而是「删得**太早**」。

---

## 三、实测证据

我按代码时序写了一版仿真（事务隔离级别 READ COMMITTED）：

```
t=1  【事务开始】
t=2  UPDATE tb_shop SET name='新名' WHERE id=1     （已写入，但未 COMMIT）
t=3  DEL cache:shop:1                              （缓存被删）
     ┌────────────────────────────────────────┐
     │  ★ 脏窗口 ★  事务未提交，缓存已空        │
     └────────────────────────────────────────┘
t=4  线程B（并发读）: GET cache:shop:1 → null       （因为刚被删）
t=5  线程B: SELECT * FROM tb_shop WHERE id=1
     → 读到【旧名】（隔离级别导致看不到未提交的新值）
t=6  线程B: SET cache:shop:1 = {"data":{"name":"旧名"},"expireTime":+30min}
     → 脏数据被写回缓存！
t=7  事务 COMMIT                                    （数据库才是新名）
```

**最终状态**：

| 位置 | 值 |
|---|---|
| MySQL | 新名 ✅ |
| Redis | **旧名** ❌，且 `expireTime` 是未来时间 |
| 后果 | 30 分钟内所有读请求都拿到旧名，**且不会触发重建**（因为信封是"新鲜"的） |

**窗口大小** = `DELETE` 执行时间 + 事务提交时间。虽然通常只有毫秒级，但店铺详情是高频接口——**并发量一大就必然踩中**。

---

## 四、根因分析

### 4.1 Spring 事务的提交时机

这是理解本 bug 的核心前提：

```
@Transactional 方法被调用
  ↓
Spring 代理拦截 → 开启事务（或加入已有事务）
  ↓
执行方法体（所有 SQL 都在事务内，未提交）
  ↓
方法 return
  ↓
← 这里才 COMMIT（在代理的后置处理里）
  ↓
返回给调用方
```

**关键**：方法体内的**任何代码**（包括 `redis.delete`）都在事务提交**之前**执行。

### 4.2 为什么 Cache Aside 没解决这个

Cache Aside 的标准顺序是「先库后删」，它解决的是：

```
❌ 先删后更：删缓存 → 并发读回填旧值 → 再更新库 → 脏数据长期驻留
✅ 先更后删：更新库 → 并发读短暂读旧值 → 删缓存 → 下次读重建新值
```

**标准 Cache Aside 假设"更新库"是一个原子且已生效的动作。** 但加了 `@Transactional` 之后，「更新库」被拆成了「写（未提交）」和「提交」两个阶段，中间插进去的 `DELETE` 就落在了错误的时机。

**换句话说：Cache Aside 的"先更后删"，前提是"更"已经生效。**

### 4.3 这个 bug 在什么情况下最危险

| 场景 | 危险度 |
|---|---|
| 单线程更新，无并发读 | 无影响 |
| 更新后立即有并发读（秒杀券上新、活动页刷新） | 🔴 高 |
| 逻辑过期缓存（永不过期） | 🔴 高（脏数据不会自愈） |
| 普通 TTL 缓存 | 🟡 中（最多脏到 TTL 到期） |

**本项目是逻辑过期，所以属于最危险的一档。**

---

## 五、生产环境真实后果

### 5.1 运营改价后价格不生效

```
运营后台改价：100 → 80
  → update() 执行，DELETE cache
  → 此刻有用户正在浏览该店铺 → 读到 100 → 写回缓存
  → 接下来 30 分钟，所有用户看到 100
  → 运营以为改价成功，实际页面没变 → 客诉
```

### 5.2 与其他缺陷的连锁

配合 [D-001](./D-001-queryById-无冷热分层.md)：

```
update 删缓存 → queryById 未命中 → 返回 null → "店铺不存在"
```

**运营改一次店铺信息，这个店铺就下线一次，还要人工重新预热。**

---

## 六、四种修复方案

### 方案 A：`TransactionSynchronization#afterCommit`（推荐）

**思路**：把删缓存注册成「事务提交后」的回调。

```java
import org.springframework.transaction.support.TransactionSynchronization;
import org.springframework.transaction.support.TransactionSynchronizationManager;

@Override
@Transactional
public Result update(Shop shop) {
    Long id = shop.getId();
    if (id == null) {
        return Result.fail("店铺id不能为空");
    }

    updateById(shop);

    // 事务提交后再删缓存，避免"缓存已删、库未提交"的窗口
    TransactionSynchronizationManager.registerSynchronization(
        new TransactionSynchronization() {
            @Override
            public void afterCommit() {
                stringRedisTemplate.delete(CACHE_SHOP_KEY + id);
            }
        }
    );

    return Result.ok();
}
```

**Java 8 可以用 lambda 简化**（`TransactionSynchronization` 是接口，有默认方法）：

```java
TransactionSynchronizationManager.registerSynchronization(
    new TransactionSynchronizationAdapter() {   // 或用匿名类实现
        @Override public void afterCommit() { ... }
    });
```

**优点**：
- 精确：只在提交成功后才删
- 事务回滚时**不删缓存**（数据没变，缓存也不该动）——这是额外的好处
- Spring 官方推荐做法

**缺点**：
- 需要 import 两个类
- 必须确保在事务上下文中调用（无事务时 `registerSynchronization` 会抛 `IllegalStateException`）

**⚠️ 注意**：如果 `update` 被非事务方式调用（比如测试里直接 new），会抛异常。稳妥写法：

```java
if (TransactionSynchronizationManager.isSynchronizationActive()) {
    TransactionSynchronizationManager.registerSynchronization(...);
} else {
    stringRedisTemplate.delete(CACHE_SHOP_KEY + id);   // 无事务时直接删
}
```

### 方案 B：把事务收窄到只包数据库操作

**思路**：不加 `@Transactional` 在方法上，改用 `TransactionTemplate` 精确控制。

```java
@Resource
private TransactionTemplate transactionTemplate;   // 构造器注入 PlatformTransactionManager

public Result update(Shop shop) {
    Long id = shop.getId();
    if (id == null) {
        return Result.fail("店铺id不能为空");
    }

    // 事务只包这一段
    transactionTemplate.execute(status -> {
        updateById(shop);
        return null;
    });

    // 事务已提交，再删缓存
    stringRedisTemplate.delete(CACHE_SHOP_KEY + id);

    return Result.ok();
}
```

**优点**：
- 事务边界一目了然（不用理解 `afterCommit` 的时机）
- 与项目里 `SeckillVoucherListener` 的编程式事务风格一致

**缺点**：
- 要注入 `TransactionTemplate`
- 失去 `@Transactional` 的声明式便利

**这个项目其实已经有先例**：`SeckillVoucherListener` 就是用 `TransactionTemplate` 的（注释里还解释了为什么不用 `@Transactional`）。

### 方案 C：延迟双删

**思路**：删两次——更新前删一次，提交后延迟再删一次。

```java
public Result update(Shop shop) {
    Long id = shop.getId();
    if (id == null) {
        return Result.fail("店铺id不能为空");
    }

    stringRedisTemplate.delete(CACHE_SHOP_KEY + id);   // 第一次：删掉旧缓存

    updateById(shop);                                   // 更新库（事务内）

    // 第二次：延迟 500ms 删，覆盖"并发读回填"的窗口
    scheduledExecutor.schedule(
        () -> stringRedisTemplate.delete(CACHE_SHOP_KEY + id),
        500, TimeUnit.MILLISECONDS);

    return Result.ok();
}
```

**优点**：
- 不依赖事务 API，实现简单
- 对"读多写少"场景有效

**缺点**：
- **延迟时间是拍的**——500ms 是经验值，慢 SQL 情况下不够
- 需要额外的调度线程池
- 本质是「碰运气」，不是精确解法
- **两次删除之间的读请求仍会写回脏数据**

**适用**：对一致性要求不高的场景，或者无法修改事务结构时的妥协方案。

### 方案 D：改缓存而非删（不推荐，但列出来对比）

**思路**：更新库之后，直接把新值写进缓存。

```java
updateById(shop);
stringRedisTemplate.opsForValue().set(CACHE_SHOP_KEY + id, JSONUtil.toJsonStr(newValue));
```

**为什么不行**（这是 Cache Aside 的经典反例）：

```
t=1  线程A: UPDATE 价格为 100
t=2  线程B: UPDATE 价格为 80
t=3  线程B: SET cache = 80    ← 先写
t=4  线程A: SET cache = 100   ← 后写，覆盖了 B
→ 数据库是 80，缓存是 100，永久不一致
```

**两次写操作没有顺序保证**，而删除是幂等的。

---

## 七、四方案对比表

| 维度 | A afterCommit | B TransactionTemplate | C 延迟双删 | D 改缓存 |
|---|---|---|---|---|
| 一致性精度 | ✅ 精确 | ✅ 精确 | ⚠️ 靠延迟 | ❌ 会乱序 |
| 改动量 | 小（+8 行） | 中（注入 + 重构） | 中（需线程池） | 小 |
| 事务回滚时行为 | ✅ 不删（正确） | ✅ 不删（正确） | ⚠️ 已删（错） | ❌ 已改（错） |
| 依赖 | Spring 事务 API | TransactionTemplate | 调度线程池 | 无 |
| 面试加分 | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐（反面教材） |
| 推荐度 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐ |

---

## 八、修复检查清单

若选方案 A：

- [ ] 加 `import`：`TransactionSynchronization` / `TransactionSynchronizationManager`
- [ ] 把 `delete` 移进 `afterCommit` 回调
- [ ] 加 `isSynchronizationActive()` 判空，兼容无事务调用
- [ ] 改注释：把「删缓存失败会留旧缓存」改成「删缓存在事务提交后执行，避免脏窗口」
- [ ] 验证：事务回滚时缓存**不应该**被删

若选方案 B：

- [ ] 注入 `TransactionTemplate`（`SeckillVoucherListener` 已有先例）
- [ ] 去掉方法上的 `@Transactional`
- [ ] 用 `transactionTemplate.execute` 包住 `updateById`
- [ ] 同样的注释修改

---

## 九、面试怎么讲

**这个问题是"高分回答"的好素材，因为它展示了你对 Spring 事务的理解深度：**

> 项目里的 `update` 用了 Cache Aside 的「先更库后删缓存」，但它加了 `@Transactional`——这里有个坑：事务提交发生在方法返回之后，而 `delete(cache)` 写在方法体里，所以执行删除时数据库**还是旧值**。这个窗口里如果来了并发读，会读到旧值并写回缓存，而逻辑过期的 key 永不过期，脏数据要活 30 分钟。
>
> 正确做法是把删缓存注册到 `TransactionSynchronization#afterCommit`，或者在事务外删。我倾向于 `afterCommit`，因为它还有个额外好处：**事务回滚时不会误删缓存**。

**三个可能的追问**：

| 追问 | 回答 |
|---|---|
| 那延迟双删行不行？ | 行，但延迟时间是拍的，慢 SQL 时不够；而且事务回滚时已经删了，会造成不必要的缓存击穿 |
| 为什么不能直接改缓存？ | 两次写操作没有顺序保证，可能旧值覆盖新值；删除是幂等的，所以选删不选改 |
| 这个窗口实际有多大？ | 等于 DELETE 执行时间 + 事务提交时间，毫秒级；但店铺详情是高频接口，并发一上来必然踩中 |

---

## 十、延伸阅读

- **关联缺陷**：[D-001](./D-001-queryById-无冷热分层.md)（删缓存后报"不存在"）、[D-014](./D-014-缓存语义混用.md)（未命中语义）
- **相关类**：[ShopServiceImpl.java](../../src/main/java/com/hmdp/service/impl/ShopServiceImpl.java)
- **概念背景**：Cache Aside 模式、Spring 事务传播与提交时机、`TransactionSynchronization` 生命周期（`beforeCommit` / `afterCommit` / `afterCompletion`）、延迟双删的局限

---

> 返回 [缺陷总览](./README.md)
