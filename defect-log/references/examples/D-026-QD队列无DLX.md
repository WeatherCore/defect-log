# D-026 · QD 队列无 DLX：消费失败的消息永久消失，且注释与实现不符

| 项 | 值 |
|---|---|
| **严重度** | 🟡 中等（消息丢失，且丢失后无任何痕迹） |
| **类型** | 真 bug（能复现的错逻辑） |
| **状态** | ⬜ 待修 |
| **发现时间** | 2026-12-03 |
| **位置** | `src/main/java/com/hmdp/config/QueueConfig.java:108-113`（`queueD`）+ `SeckillVoucherListener.java:154-155` |
| **修复成本** | 低（配 DLX + 建终极死信队列，约 20 分钟） |

---

## 一、一句话描述

`basicNack(requeue=false)` 的语义是"拒收且不重回队列"。在 QA 队列上，这会让消息按死信配置转入 QD；但 **QD 队列自己没有配 DLX**——所以从 QD 消费失败的消息，会被 Broker **直接丢弃，永久消失**。

代码注释说"转给死信队列重试一次，不是丢弃"，**这句话只对 QA 成立，对 QD 是错的。**

---

## 二、代码事实

### 2.1 QA 队列配了完整死信（正确）

`QueueConfig.java:83-96`：

```java
@Bean("queueA")
public Queue queueA() {
    Map<String, Object> arguments = new HashMap<>();
    arguments.put("x-dead-letter-exchange", Y_DEAD_LETTER_EXCHANGE);       // → Y 交换机
    arguments.put("x-dead-letter-routing-key", DEAD_LETTER_ROUTING_KEY);   // → YD
    arguments.put("x-message-ttl", 10000);                                 // 10s TTL

    return QueueBuilder.durable(QUEUE_A)
            .withArguments(arguments)
            .build();
}
```

### 2.2 QD 队列没配 DLX（问题所在）

`QueueConfig.java:108-113`：

```java
@Bean("queueD")
public Queue queueD(){
    return QueueBuilder.durable(DEAD_LETTER_QUEUE_D)
            .build();   // ← 没有任何 arguments，没有 x-dead-letter-exchange
}
```

### 2.3 消费失败时的 NACK

`SeckillVoucherListener.java:154-155`：

```java
// 注释（第 154 行）
// "转给死信队列重试一次"，不是丢弃：死信队列里的消息，Broker 依然会重新投递
channel.basicNack(deliveryTag, false, false);
```

**这个注释对 QD 消费失败的情况是错的。**

---

## 三、消息的完整生命周期（实测推演）

```
1. 生产端发消息 → X 交换机 → QA 队列
       ↓
2. receivedA 消费
       ├─ 成功 → basicAck → 出队，结束 ✅
       └─ 失败 → basicNack(requeue=false)
              ↓ 按 QA 的死信配置
3.        → Y 交换机 → YD 路由 → QD 队列
              ↓
4. receivedD 消费
       ├─ 成功 → basicAck → 出队，结束 ✅
       └─ 失败 → basicNack(requeue=false)
              ↓ QD 【没有配 DLX】
5.        → 💀 Broker 直接丢弃，永久消失
```

**关键点**：

| 队列 | 有 DLX 吗 | 失败后 |
|---|---|---|
| QA | ✅ | 转入 QD（有一次重试） |
| **QD** | ❌ | **直接丢弃** |

**所以一条消息最多被消费 2 次**（QA 一次、QD 一次），第 2 次失败就彻底没了。

---

## 四、这为什么是问题

### 4.1 消息丢失无痕迹

```
QD 消费失败 → log.error("消费异常...") → NACK → 消息消失
```

**日志里有一条 error，但消息本身没了**。事后想重新处理？**没有原始数据**。

### 4.2 与"死信队列"的语义冲突

"死信队列"的标准定义是：**消费失败的消息的收容所**，通常需要人工干预。

**本项目里 QD 变成了"第二次尝试的机会"，第 2 次失败就丢**——这更像是"一次性重试队列"，不是真正的死信队列。

### 4.3 注释误导

```java
// SeckillVoucherListener.java:75
* 采用手动确认：处理成功 basicAck；任何异常 basicNack(requeue=false) 丢弃，避免毒消息被无限重投阻塞队列。
```

**这里说"丢弃"还算准确。**

但 L154：

```java
// "转给死信队列重试一次"，不是丢弃：死信队列里的消息，Broker 依然会重新投递
```

**对 QD 来说，这句是彻头彻尾的错误**——QD 里 NACK 就是丢弃。

---

## 五、修复方案

### 方案 A：QD 也配 DLX，指向"终极死信队列"（推荐）

**思路**：加一层，QD 失败的消息转入 `QD_FINAL`，这个队列**只存不消费**，供人工排查。

**`QueueConfig` 改造**：

```java
// 新增常量
public static final String FINAL_DEAD_EXCHANGE = "Y_FINAL";
public static final String FINAL_DEAD_QUEUE = "QD_FINAL";
public static final String FINAL_DEAD_ROUTING_KEY = "YF";

// 新增：终极死信交换机
@Bean("finalDeadExchange")
public DirectExchange finalDeadExchange() {
    return new DirectExchange(FINAL_DEAD_EXCHANGE);
}

// 新增：终极死信队列（只存不消费）
@Bean("finalDeadQueue")
public Queue finalDeadQueue() {
    return QueueBuilder.durable(FINAL_DEAD_QUEUE).build();
}

// 新增：绑定
@Bean
public Binding finalDeadBinding(@Qualifier("finalDeadQueue") Queue q,
                                @Qualifier("finalDeadExchange") DirectExchange e) {
    return BindingBuilder.bind(q).to(e).with(FINAL_DEAD_ROUTING_KEY);
}

// 改造 QD：配上 DLX
@Bean("queueD")
public Queue queueD(){
    Map<String, Object> args = new HashMap<>();
    args.put("x-dead-letter-exchange", FINAL_DEAD_EXCHANGE);
    args.put("x-dead-letter-routing-key", FINAL_DEAD_ROUTING_KEY);
    return QueueBuilder.durable(DEAD_LETTER_QUEUE_D)
            .withArguments(args)
            .build();
}
```

**消息生命周期变成**：

```
QA 失败 → QD → 失败 → QD_FINAL（永久留存，等人工处理）
```

**好处**：
- **消息永远不丢**，最差情况留在 `QD_FINAL`
- 运营能通过 RabbitMQ 管理台查看堆积
- 符合"死信队列"的标准语义

**坏处**：
- 需要人工巡检 `QD_FINAL`
- 如果没人处理，队列会一直涨（但至少"数据在"，不是"丢了"）

### 方案 B：改成重试队列 + 延迟（更优雅）

**思路**：用 RabbitMQ 延迟插件，实现"指数退避重试"，而不是简单的一次死信。

```
QA 失败 → 延迟队列（1s）→ 重试
     失败 → 延迟队列（10s）→ 重试
     失败 → 延迟队列（60s）→ 重试
     3 次都失败 → QD_FINAL（人工处理）
```

**好处**：
- 应对瞬时故障（网络抖动、DB 短暂不可用）更有效
- 减少人工介入

**坏处**：
- 需要装 `rabbitmq_delayed_message_exchange` 插件
- 拓扑复杂
- **幂等逻辑必须更严谨**（重试次数增加）

**适用**：生产环境。这个项目作为教学可以不做。

### 方案 C：QD 不消费，纯存档（最简单）

**思路**：**去掉 `receivedD`**，让 QD 只收不消费。

```java
// 删除这个方法
// @RabbitListener(queues = QueueConfig.DEAD_LETTER_QUEUE_D)
// public void receivedD(Message message, Channel channel) { ... }
```

**这样**：
- QA 失败 → 进 QD → **永久留存**
- 不做第二次尝试，但数据不丢

**好处**：
- 改动最小（删一个方法）
- 消息绝不丢失
- 语义清晰：**QD 就是"失败的收容所"**

**坏处**：
- 失去"自动重试一次"的能力（本来也没多大用——如果第一次失败是因为业务错误，第二次大概率也失败）
- 需要人工定期处理 QD

**这个方案其实很合理**——**因为"重试一次"对于订单落库这种幂等操作，收益远小于"数据不丢"的价值。**

---

## 六、三方案对比

| 维度 | A 加 DLX 到 QD_FINAL | B 延迟插件重试 | C QD 只存档 |
|---|---|---|---|
| 消息是否丢失 | ✅ 不丢 | ✅ 不丢 | ✅ 不丢 |
| 自动重试次数 | 2 次 | **4 次**（指数退避） | **1 次** |
| 改动量 | 中（+3 个 Bean） | 大（+插件依赖） | **极小**（删一个方法） |
| 依赖外部组件 | ✅ 无 | ❌ RabbitMQ 插件 | ✅ 无 |
| 人工负担 | 中（巡检 QD_FINAL） | 低 | 中（巡检 QD） |
| 推荐度 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |

**建议**：**方案 A**（保留重试能力 + 数据不丢）。如果要最省事，方案 C 也够用。

---

## 七、同时要改的注释（这个很重要）

### 注释 1：`SeckillVoucherListener.java:154`

```java
// 现在（错误）
// "转给死信队列重试一次"，不是丢弃：死信队列里的消息，Broker 依然会重新投递
channel.basicNack(deliveryTag, false, false);

// 改成（准确）
// NACK(requeue=false) 会让消息按【当前队列】的死信配置流转：
//   · 从 QA 失败 → 进 QD（有一次重试机会）
//   · 从 QD 失败 → QD 无 DLX 配置 → Broker 直接丢弃，永久消失
channel.basicNack(deliveryTag, false, false);
```

### 注释 2：`SeckillVoucherListener.java:75`

```java
// 现在
* 采用手动确认：处理成功 basicAck；任何异常 basicNack(requeue=false) 丢弃，避免毒消息被无限重投阻塞队列。

// 改成（更准确）
* 采用手动确认：处理成功 basicAck；任何异常 basicNack(requeue=false)。
* 注意：NACK 不等于丢弃 —— 会按当前队列的死信配置流转：
*   QA 的消息会被转入 QD 重试一次；QD 的消息因无 DLX 配置而被 Broker 丢弃。
```

### 注释 3：`QueueConfig.java:112`

```java
// 现在
return QueueBuilder.durable(DEAD_LETTER_QUEUE_D)   // 同样持久化：死信也是不能丢的资产
        .build();   // 无额外 arguments：死信在这里要么被消费掉，要么 ACK 丢弃，不再二次转发

// 问题：注释说"要么被消费掉，要么 ACK 丢弃"——但实际是 NACK 丢弃，且没有二次转发
// 改成（在方案 A 落地后）
Map<String, Object> args = new HashMap<>();
args.put("x-dead-letter-exchange", FINAL_DEAD_EXCHANGE);
args.put("x-dead-letter-routing-key", FINAL_DEAD_ROUTING_KEY);
return QueueBuilder.durable(DEAD_LETTER_QUEUE_D)
        .withArguments(args)
        .build();   // 二次失败的消息转入 QD_FINAL 永久留存，不再丢失
```

---

## 八、修复检查清单

若选方案 A：

- [ ] `QueueConfig` 新增 `FINAL_DEAD_EXCHANGE` / `FINAL_DEAD_QUEUE` / `FINAL_DEAD_ROUTING_KEY` 常量
- [ ] 新增 `finalDeadExchange()` / `finalDeadQueue()` / `finalDeadBinding()` 三个 Bean
- [ ] `queueD()` 加 `withArguments(args)` 配 DLX
- [ ] 修改三处注释（L154、L75、QueueConfig L112）
- [ ] 验证：手动让 `receivedD` 抛异常，检查 `QD_FINAL` 里有消息
- [ ] 写一个运维说明：如何查看和重放 `QD_FINAL` 里的消息

若选方案 C：

- [ ] 注释掉或删除 `receivedD` 方法
- [ ] 修改注释说明"QD 只存档不消费"
- [ ] 写运维说明：如何人工处理 QD 里的消息

---

## 九、面试怎么讲

> 项目做了两层消息兜底：QA 队列带 10 秒 TTL 和死信路由，消息消费失败会转入 QD。但有个漏洞——**QD 自己没配 DLX**，所以从 QD 消费失败的消息会被 Broker 直接丢弃，永久消失。
>
> 代码注释写的是"转给死信队列重试一次，不是丢弃"，这句话只对 QA 成立，对 QD 是错的。
>
> 修法有两种：一是给 QD 也配 DLX，指向一个"终极死信队列"QD_FINAL，只存不消费供人工排查；二是干脆让 QD 只存档不消费——因为对订单落库这种幂等操作来说，"重试一次"的收益远小于"数据不丢"。

---

## 十、延伸阅读

- **关联缺陷**：[D-025](./D-025-扣库存失败只warn.md)（失败处理的另一半）、[D-011](./D-011-死信TTL语义.md)（TTL 语义的误读）
- **相关文件**：[QueueConfig.java](../../src/main/java/com/hmdp/config/QueueConfig.java) / [SeckillVoucherListener.java](../../src/main/java/com/hmdp/listener/SeckillVoucherListener.java)
- **概念背景**：RabbitMQ 死信（DLX）机制、`basicNack` 的 `requeue` 参数语义、死信循环、延迟消息插件
