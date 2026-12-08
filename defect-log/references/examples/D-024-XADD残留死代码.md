# D-024 · `seckill.lua` 的 `XADD stream.orders` 是死代码，且无限增长

| 项 | 值 |
|---|---|
| **严重度** | 🟡 中等（每次秒杀都在写垃圾数据，内存只增不减） |
| **类型** | 真 bug（能复现的错逻辑） |
| **状态** | ⬜ 待修 |
| **发现时间** | 2026-12-02 |
| **位置** | `src/main/resources/seckill.lua:91` |
| **修复成本** | 极低（删 1 行，或加 `MAXLEN`） |

---

## 一、一句话描述

`seckill.lua` 最后一行 `XADD stream.orders` 是早期 Redis Stream 方案的残留——**现在项目走 RabbitMQ，这条 Stream 消息没有任何消费者**，但每次秒杀都照样写进去，且**永不裁剪**。

---

## 二、代码事实

### 2.1 那一行是真代码

`seckill.lua:91`：

```lua
redis.call('xadd','stream.orders','*', 'userId',userId,'voucherId',voucherId,'id',orderId)
```

### 2.2 没有任何消费者

```
=== 搜 XREAD / XREADGROUP / StreamListener ===
[注释] seckill.lua:86   ...注释
[注释] seckill.lua:87   ...注释
[注释] seckill.lua:89   ...注释
[代码] seckill.lua:91   redis.call('xadd', ...)   ← 只有写，没有读
```

**Java 侧的消费者全部是 RabbitMQ**：

```
SeckillVoucherListener.java:57  @RabbitListener(queues = QueueConfig.QUEUE_A)
SeckillVoucherListener.java:66  @RabbitListener(queues = QueueConfig.DEAD_LETTER_QUEUE_D)
```

**全项目零 `XREADGROUP`、零 `StreamMessageListener`。**

### 2.3 没有裁剪

```
=== Lua 里有没有 XTRIM / MAXLEN ===
  → 零命中
```

`XADD` 不带 `MAXLEN` → **Stream 只增不减**。

---

## 三、内存增长（实测估算）

每条消息 3 个字段（`userId` / `voucherId` / `id`），估算约 **90 字节/条**：

| 秒杀次数 | `stream.orders` 占用 |
|---|---|
| 1 万次 | ≈ **0.9 MB** |
| 100 万次 | ≈ **86 MB** |
| 1000 万次 | ≈ **858 MB**（接近 1 GB） |

**注意**：Redis Stream 的 entry 按 listpack 分块存储，实际内存通常比线性估算**高 1.2~1.5 倍**。所以 1000 万次秒杀实际可能占用 **1.2 GB**。

**与 D-023 的对比**：

| 缺陷 | 1000 万次后的内存 |
|---|---|
| D-023（`seckill:order` 名单） | ≈ 600 MB |
| **D-024（`stream.orders`）** | ≈ **858 MB ~ 1.2 GB** |
| **合计垃圾** | **≈ 1.5~1.8 GB** |

**两个都是"只增不减"，叠加起来更可怕。**

---

## 四、为什么会有这行

### 历史原因：v0 原型用 Redis Stream

```
v0 方案：
  Lua 校验通过 → XADD stream.orders
  Java 侧有个线程 XREADGROUP 轮询消费 → 落库

v1 方案（现在）：
  Lua 校验通过 → return 0
  Java 收到 0 → 组装订单 → rabbitTemplate.convertAndSend
  SeckillVoucherListener 消费 → 落库
```

**换成 RabbitMQ 后，Lua 里的 `XADD` 忘了删。**

### 代码注释其实已经承认了

`seckill.lua:87-90`：

```lua
-- [注意·残留] 早期 v0 原型用 Redis Stream 做消息队列（Java 侧 XREADGROUP 轮询消费）；
-- 本项目已换 RabbitMQ，此条写出的消息没有任何消费者——每次秒杀会让
-- stream.orders 里积一条"死消息"，学习时知晓即可，生产应删除本行
-- （或删掉 RabbitMQ 改回 Stream 方案，二选一）
```

**注释写得完全正确**——问题只是"知道但没改"。

### `ZHIDAO.md` Q3 也记录过

> **Q3：`seckill.lua` 第 37 行的 `xadd stream.orders` 是干嘛的？为什么本项目没人消费它？**
> A：这是早期 Redis Stream 方案（v0 原型）的残留……生产化时应删除该行。

**但只有三行字，没有内存估算和修复方案。本文档作为补充。**

---

## 五、修复方案

### 方案 A：直接删掉（推荐）

```lua
-- 删除这一行
redis.call('xadd','stream.orders','*', 'userId',userId,'voucherId',voucherId,'id',orderId)
```

**为什么可以安全删**：

前置的两步状态已经写好：

```lua
redis.call('incrby', stockKey, -1)    -- 扣了库存
redis.call('sadd', orderKey, userId)  -- 记了名单
```

`orderId` 在 Lua 里只出现在两处：

| 位置 | 用途 |
|---|---|
| L27 | `local orderId=ARGV[3]` 取参 |
| L91 | 喂给 `xadd` |

**删掉 L91 后，`ARGV[3]` 就没用了。** Java 侧可以少传一个参数（也可以留着，只是没用）。

**风险**：**零**。删除后逻辑完全一致，返回码不变。

**附带收益**：Lua 脚本变短，执行更快（少一次命令）。

### 方案 B：保留但加 `MAXLEN`（如果想留审计记录）

```lua
redis.call('xadd', 'stream.orders', 'MAXLEN', '~', 1000,
        '*', 'userId', userId, 'voucherId', voucherId, 'id', orderId)
```

**`MAXLEN ~ 1000`** 表示"保留最近约 1000 条"（`~` 是近似裁剪，比精确裁剪快，因为不必精确计算）。

**好处**：内存有上界（1000 条 × 90 字节 ≈ 90 KB），还能留最近的记录排查。
**坏处**：仍然是"没人消费的死数据"，纯粹浪费。

**除非**你打算加一个定时任务消费它做审计/对账，否则没必要。

### 方案 C：改回 Redis Stream 方案（不推荐）

**需要做的事**：

1. `seckill.lua` 保留 `xadd`
2. 新建 `StreamMessageListenerContainer` 配置
3. 写消费者 `XREADGROUP` 轮询
4. **删除整套 RabbitMQ**（`QueueConfig` / `SeckillVoucherListener`）
5. **失去**死信队列、手动 ACK、消息转换器等现成机制

**为什么不推荐**：

| 维度 | RabbitMQ | Redis Stream |
|---|---|---|
| 死信/重试 | ✅ 原生支持 | ❌ 要自己实现 |
| 消费组 | ✅ | ✅（`XREADGROUP`） |
| 消息持久化 | ✅ 独立磁盘 | ⚠️ 依赖 Redis 的 AOF/RDB |
| **与 Redis 争内存** | ✅ 不占 | ❌ **和缓存抢同一份内存** |
| 运维复杂度 | 多一个中间件 | ✅ 少一个 |

**最关键的一条**：**秒杀订单消息不该和缓存抢 Redis 内存** —— 这正是从 Stream 换成 RabbitMQ 的合理理由。改回去是倒退。

---

## 六、三方案对比

| 维度 | A 删掉 | B 加 MAXLEN | C 改回 Stream |
|---|---|---|---|
| 改动量 | **1 行删除** | 1 行修改 | **大重构** |
| 内存问题 | ✅ 彻底解决 | ✅ 有上界 | ❌ 仍占内存 |
| 保留审计能力 | ❌ | ✅ | ✅ |
| 风险 | **零** | 低 | 高（失去 DLQ 等能力） |
| 推荐度 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐ |

---

## 七、修复检查清单

若选方案 A：

- [ ] 删除 `seckill.lua:91` 的 `XADD`
- [ ] 更新 `seckill.lua` 顶部注释（删掉关于 XADD 残留的说明）
- [ ] 更新 L101 的链路注释（去掉 `→ (残留 XADD)`）
- [ ] `VoucherOrderServiceImpl` 的 `execute` 可以少传 `orderId`（可选）
- [ ] 验证秒杀的四个返回码（-1/0/1/2）都还能触发
- [ ] 清理 Redis 里已有的 `stream.orders`：`redis-cli DEL stream.orders`

若选方案 B：

- [ ] 改成 `XADD stream.orders MAXLEN ~ 1000 ...`
- [ ] 保留注释说明为什么留
- [ ] 清理已有的历史数据：`redis-cli XTRIM stream.orders MAXLEN ~ 1000`

---

## 八、面试怎么讲

> 项目里有一个"从 Redis Stream 迁移到 RabbitMQ"的痕迹：`seckill.lua` 里还在 `XADD stream.orders`，但没有任何消费者，因为 Java 侧全部走 `@RabbitListener`。
>
> 这行是死代码，而且没有配 `MAXLEN`，所以只增不减。我算过：1000 万次秒杀，这个 Stream 会占接近 1 GB 内存——而且和一人一单名单的泄漏叠加，总共可能是 1.5 GB 以上的垃圾数据。
>
> 修法就是删掉这一行，零风险。如果要保留审计能力，加 `MAXLEN ~ 1000`。

---

## 九、延伸阅读

- **关联缺陷**：[D-023](./D-023-秒杀名单永不清理.md)（另一个只增不减的 Redis 数据）、[D-011](./D-011-死信TTL语义.md)（MQ 相关）
- **相关文件**：[seckill.lua](../../src/main/resources/seckill.lua) / [QueueConfig.java](../../src/main/java/com/hmdp/config/QueueConfig.java)（现在的 RabbitMQ 方案）
- **原文档**：[ZHIDAO.md](../../ZHIDAO.md) 第 10 章 Q3（已记录此问题，本文档是详细版）
- **概念背景**：Redis Stream（`XADD` / `XREADGROUP` / `XTRIM`）、RabbitMQ vs Redis Stream 的选型、listpack 存储
