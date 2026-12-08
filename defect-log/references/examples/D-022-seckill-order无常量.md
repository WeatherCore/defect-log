# D-022 · `seckill:order:` 无对应常量，`seckill:stock:` 双份定义

| 项 | 值 |
|---|---|
| **严重度** | 🟡 中等（改 key 时容易漏改，无编译期保护） |
| **类型** | 设计缺陷 |
| **状态** | ⬜ 待修 |
| **发现时间** | 2026-12-02 |
| **位置** | `src/main/resources/seckill.lua:31,34` + `src/main/java/com/hmdp/utils/RedisConstants.java` |
| **修复成本** | 低（补常量 + 改 Lua 取参方式，约 20 分钟） |

---

## 一、一句话描述

秒杀用到的两个 Redis key —— `seckill:stock:` 和 `seckill:order:` —— **全部硬编码在 Lua 脚本内部**。其中 `seckill:order:` **在 Java 侧连对应的常量都不存在**，`seckill:stock:` 则**在 Java 和 Lua 各写了一份**。改 key 名时没有任何机制保证两边同步。

---

## 二、代码事实

### 2.1 `RedisConstants` 里只有 11 个常量

```
LOGIN_CODE_KEY    = "login:code:"
LOGIN_USER_KEY    = "login:token:"
CACHE_SHOP_KEY    = "cache:shop:"
LOCK_SHOP_KEY     = "lock:shop:"
SECKILL_STOCK_KEY = "seckill:stock:"      ← 有
BLOG_LIKED_KEY    = "blog:liked:"
FEED_KEY          = "feed:"
FOLLOW_KEY        = "follows:"
SHOP_GEO_KEY      = "shop:geo:"
USER_SIGN_KEY     = "sign:"
SHOP_TYPE_KEY     = "shop_type:"
                                   ← seckill:order: 没有
```

### 2.2 Lua 侧自己拼 key

`seckill.lua:31,34`：

```lua
local stockKey='seckill:stock:' .. voucherId
local orderKey='seckill:order:' .. voucherId
```

### 2.3 Java 侧传的是空 KEYS

`VoucherOrderServiceImpl:118`：

```java
Long result = stringRedisTemplate.execute(
        SECKILL_SCRIPT,
        Collections.emptyList(),        // ← KEYS 传空
        voucherId.toString(), userId.toString(), String.valueOf(orderId));
```

### 2.4 `seckill:order:` 在 Java 代码里零出现

精确判定（去掉行内注释后）：

```
VoucherOrderServiceImpl.java:153  在代码部分? False   ← 行内注释里的文字
VoucherOrderServiceImpl.java:154  在代码部分? False   ← 行内注释里的文字
```

**Java 侧完全不知道有这个 key 存在。**

---

## 三、对比：`unLock.lua` 的正确姿势

```lua
-- unLock.lua
if(redis.call('get',KEYS[1])==ARGV[1]) then
    return redis.call('del',KEYS[1])
end
```

```java
// SimpleRedisLock.java:76
stringRedisTemplate.execute(
        UNLOCK_SCRIPT,
        Collections.singletonList(KEY_PREFIX + name),   // ← key 从 Java 传入
        threadId);
```

**key 的构造逻辑在 Java 侧（单一事实来源），Lua 只负责用 `KEYS[1]` 取用。**

**`seckill.lua` 正好相反**：key 的构造在 Lua 里，Java 侧完全不知情。

---

## 四、为什么会出现这种分裂

### 直接原因：Lua 跑在 Redis 里，import 不到 Java 常量

```java
// RedisConstants.java
public static final String SECKILL_STOCK_KEY = "seckill:stock:";
```

**Lua 脚本运行在 Redis 服务端，不是 JVM 里** —— 它无法 `import com.hmdp.utils.RedisConstants`。

所以 `seckill:stock:` 被迫在两边各写一份：

| 位置 | 用途 |
|---|---|
| `RedisConstants.SECKILL_STOCK_KEY` | Java 侧写库存时用（`VoucherServiceImpl:78`、`VoucherOrderServiceImpl:98`） |
| `seckill.lua:31` 字面量 | Lua 侧读/扣库存时用 |

**两份必须永远一致，但编译器不会检查。**

### `seckill:order:` 更糟：只有一份，且在 Lua 里

它是**唯一的、没有任何 Java 侧映射**的 key。

---

## 五、这个问题会怎么咬人

### 场景 1：改 key 名（最可能发生）

假设想把 `seckill:stock:` 改成 `seckill:v2:stock:`：

```
1. 改 RedisConstants.SECKILL_STOCK_KEY = "seckill:v2:stock:"
2. 忘了改 seckill.lua:31
   ↓
3. 预热写入 seckill:v2:stock:10 = 100
4. Lua 读 seckill:stock:10 → nil
5. return -1 → 所有秒杀返回"秒杀失败"
```

**没有编译错误、没有启动报错**，只有上线后秒杀全挂。

### 场景 2：想加监控/统计

想在 Java 侧统计"每个券的已下单人数"：

```java
// 想查这个 Set 的大小
stringRedisTemplate.opsForSet().size(SECKILL_ORDER_KEY + voucherId);
//                                    ↑ 这个常量不存在，只能硬编码 "seckill:order:"
```

**硬编码会再次分裂。**

### 场景 3：想做补偿逻辑（配合 D-025）

D-025 里写的补偿方案需要：

```java
stringRedisTemplate.opsForSet().remove(
        RedisConstants.SECKILL_ORDER_KEY + voucherId,   // ← 常量不存在！
        userId.toString());
```

**想修 D-025 会先被 D-022 卡住。**

---

## 六、三种修复方案

### 方案 A：全部通过 KEYS 传进去（推荐，一次解决多个问题）

**`seckill.lua` 改造**：

```lua
-- 参数约定（改由 Java 传入，不再硬编码）
-- KEYS[1] = seckill:stock:{voucherId}
-- KEYS[2] = seckill:order:{voucherId}
-- ARGV[1] = userId
-- ARGV[2] = orderId

local stockKey = KEYS[1]
local orderKey = KEYS[2]
local userId   = ARGV[1]
local orderId  = ARGV[2]

local stock = tonumber(redis.call('get', stockKey))
if stock == nil then return -1 end
if stock <= 0 then return 1 end
if redis.call('sismember', orderKey, userId) == 1 then return 2 end

redis.call('incrby', stockKey, -1)
redis.call('sadd', orderKey, userId)
return 0
```

**`RedisConstants` 补常量**：

```java
// 秒杀已下单名单：Set，member=已下单用户id（一人一单判重）
public static final String SECKILL_ORDER_KEY = "seckill:order:";
```

**`VoucherOrderServiceImpl` 改造**：

```java
Long result = stringRedisTemplate.execute(
        SECKILL_SCRIPT,
        Arrays.asList(
                RedisConstants.SECKILL_STOCK_KEY + voucherId,
                RedisConstants.SECKILL_ORDER_KEY + voucherId),
        userId.toString(), String.valueOf(orderId));
```

**这同时解决了三个问题**：
1. D-022（无常量 + 双份定义）→ **单一事实来源在 Java**
2. 为 D-025 的补偿逻辑提供常量支持
3. 部分改善 D-010（上 Cluster 的前提，但仍需 hash tag）

### 方案 B：只补常量，不改传参方式（最小改动）

在 `RedisConstants` 补：

```java
public static final String SECKILL_ORDER_KEY = "seckill:order:";
```

**然后在 `seckill.lua` 顶部加一段注释**，说明它必须与 Java 常量一致：

```lua
-- ⚠ 硬编码警告：以下两个 key 前缀必须与 Java 侧 RedisConstants 保持一致
--   seckill:stock:  ↔ RedisConstants.SECKILL_STOCK_KEY
--   seckill:order:  ↔ RedisConstants.SECKILL_ORDER_KEY
--   改动任一侧必须同步另一侧（无编译期检查）
```

**好处**：改动最小，5 分钟。
**坏处**：仍然是两份定义，靠人自觉。

### 方案 C：在启动时做一次自动校验（防御性）

写一个 `@PostConstruct` 检查：

```java
@PostConstruct
public void checkKeyConsistency() {
    String luaContent = "seckill.lua 的内容";   // 从 classpath 读
    if (!luaContent.contains(RedisConstants.SECKILL_STOCK_KEY)) {
        throw new IllegalStateException("seckill.lua 里的 stock key 与 RedisConstants 不一致！");
    }
    if (!luaContent.contains(RedisConstants.SECKILL_ORDER_KEY)) {
        throw new IllegalStateException("seckill.lua 里的 order key 与 RedisConstants 不一致！");
    }
}
```

**好处**：启动时就报错，不会等到线上。
**坏处**：字符串匹配比较脆（注释里出现也算匹配），但作为兜底够用。

---

## 七、三方案对比

| 维度 | A 走 KEYS | B 只补常量 | C 启动校验 |
|---|---|---|---|
| 单一事实来源 | ✅ | ❌ 仍两份 | ❌ 仍两份 |
| 改动量 | 中（Lua + Java 都改） | **极小** | 小 |
| 编译期保护 | ❌（但运行时集中） | ❌ | ⚠️ 启动时 |
| 顺带解决 D-025 补偿 | ✅ | ⚠️ 部分 | ⚠️ 部分 |
| 上 Cluster 的铺垫 | ✅ | ❌ | ❌ |
| 推荐度 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |

---

## 八、修复检查清单

若选方案 A：

- [ ] `RedisConstants` 新增 `SECKILL_ORDER_KEY`
- [ ] `seckill.lua` 改用 `KEYS[1]` / `KEYS[2]`
- [ ] `VoucherOrderServiceImpl` 的 `execute` 传 `Arrays.asList(...)`
- [ ] 更新 Lua 顶部注释里的参数说明
- [ ] 验证：秒杀全链路跑通（-1 / 0 / 1 / 2 四个返回码都能触发）

若选方案 B：

- [ ] `RedisConstants` 新增 `SECKILL_ORDER_KEY`
- [ ] `seckill.lua` 顶部加硬编码警告注释
- [ ] `RedisConstants` 顶部加反向提示（改这里时要同步改 Lua）

---

## 九、面试怎么讲

> 秒杀用的两个 Redis key 都是硬编码在 Lua 里的。`seckill:stock:` 在 Java 侧有常量、在 Lua 里又写了一份；`seckill:order:` 更彻底，Java 侧连常量都没有。
>
> 根因是 Lua 跑在 Redis 服务端、import 不到 Java 常量。但项目里 `unLock.lua` 做对了一件事：**key 通过 `KEYS[1]` 从 Java 传进去**，这样单一事实来源在 Java，不会分裂。
>
> 我倾向把 `seckill.lua` 也改成这个写法——顺带解决了两个问题：一是为补偿逻辑（D-025）提供常量支持，二是在上 Redis Cluster 时，key 必须走 KEYS 才能算槽位。

---

## 十、延伸阅读

- **关联缺陷**：[D-023](./D-023-秒杀名单永不清理.md)（同一个 Set 的内存问题）、[D-025](./D-025-扣库存失败只warn.md)（补偿逻辑需要这个常量）、[D-010](./D-010-lua-ARGV传key.md)（上 Cluster 的问题）
- **相关文件**：[seckill.lua](../../src/main/resources/seckill.lua) / [RedisConstants.java](../../src/main/java/com/hmdp/utils/RedisConstants.java) / [unLock.lua](../../src/main/resources/unLock.lua)（正确姿势的对照）
- **概念背景**：Redis Lua 的 `KEYS` vs `ARGV`、单一事实来源原则、配置外置
