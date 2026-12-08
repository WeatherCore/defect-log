# D-001 · `queryById` 无冷热分层，未预热 id 全部报「店铺不存在」

| 项 | 值 |
|---|---|
| **严重度** | 🔴 致命（功能性错误，用户可见） |
| **类型** | 设计缺陷（能跑但不合理） |
| **状态** | ⬜ 待修 |
| **发现时间** | 2026-12-01（通读 `ShopServiceImpl` 时） |
| **影响范围** | 所有 `/shop/{id}` 请求 |
| **修复成本** | 中（需要新增热点判定机制，约 1~2 小时） |

---

## 一、一句话描述

`queryById` 无条件走「逻辑过期」模板，而该模板在缓存未命中时**直接返回 null、不查库**。于是任何**没有预热过**的店铺 id，都会被报「店铺不存在」——哪怕它在数据库里好好躺着。

---

## 二、代码事实

### 2.1 调用链

```
GET /shop/{id}
  → ShopController#queryShopById              (controller/ShopController.java:39)
    → ShopServiceImpl#queryById               (service/impl/ShopServiceImpl.java:54)
      → CacheClient#queryWithLogicalExpire    (utils/CacheClient.java:149)
        → GET cache:shop:{id}
          → isBlank(json) ? return null       (utils/CacheClient.java:158-162)
    → if (shop == null) Result.fail("店铺不存在！")  (ShopServiceImpl.java:63-65)
```

### 2.2 关键代码

**`ShopServiceImpl#queryById`（第 54-69 行）** —— 无任何分支，全部流量走同一个模板：

```java
public Result queryById(Long id) {
    Shop shop = cacheClient.queryWithLogicalExpire(
            CACHE_SHOP_KEY, id, Shop.class, this::getById, CACHE_SHOP_TTL, TimeUnit.MINUTES);

    if (shop == null) {
        return Result.fail("店铺不存在！");   // ← 未预热的店也走这里
    }
    return Result.ok(shop);
}
```

**`CacheClient#queryWithLogicalExpire`（第 158-162 行）** —— 未命中不查库：

```java
if (StrUtil.isBlank(json)) {
    // [注意] 未命中直接返回 null 而非查库！逻辑过期方案的前提是热点数据已预热
    return null;
}
```

---

## 三、实测证据

我写了一个仿真程序，复刻 `queryWithLogicalExpire` 的完整骨架，用 100 家店的数据库 + 只预热 1 家的 Redis 跑了一遍：

```
════════════════════════════════════════════════════════════
 场景：库里有 100 家店，但只预热了 1 号店（首页推荐的那家）
════════════════════════════════════════════════════════════
  预热后 Redis 里的 key：[cache:shop:1]

  现在模拟 100 个用户各查一家店：

  结果统计：
    查询成功 = 1 家
    返回"店铺不存在" = 99 家   ← 💥 它们在数据库里明明都存在
    前 5 个被误判的 id：[2, 3, 4, 5, 6] ...

  ⚠ 关键：查失败的 99 次，一次数据库都没查（0 次 SQL）
     因为它们在第 1 步（key 不存在）就 return null 了
```

**对照实验**：把同样的 100 次查询换成 `queryWithPassThrough`（穿透模板）：

```
    查询成功 = 100 / 100
    查库次数 = 100 次（每家一次，全部命中）
    → 冷数据全部正确返回，代价是首次查库
```

**同一个数据集，两个模板：1/100 vs 100/100。**

---

## 四、根因分析

### 4.1 不是"写错了"，是"假设没被满足"

逻辑过期方案的设计假设非常明确：

> **「这个 key 一定在 Redis 里，我只需要判断它新不新。」**

这个假设来自它的核心机制：**缓存永不物理过期**（写入时不带 TTL）。既然永不删除，那"不存在"就是不可能事件。

所以当 key 真的不存在时，代码只能理解为「这条数据不该用这个模板」。

**问题在于：这个假设需要有外力保证，而项目没有提供这个外力。**

### 4.2 项目里缺失的四样东西

我逐项核对过，**没有任何一处**实现了"保证数据都在缓存里"：

| 应该有 | 实际状态 | 证据 |
|---|---|---|
| 热点判定（哪些 id 该预热） | ❌ 不存在 | 无 `isHot` / `hot:shops` / 任何标记字段 |
| 自动预热（启动时批量灌） | ❌ 不存在 | `saveShop2Redis` 零调用，只在测试类手动跑 |
| 未预热的兜底 | ❌ 不存在 | `queryWithPassThrough` 零调用 |
| 运维/告警（未命中率监控） | ❌ 不存在 | 无任何日志/指标 |

**四道防线全空，只剩一个裸假设。**

### 4.3 为什么教学场景"能跑"

原版课程的示例数据量很小（几十家店），如果作者把**全部店铺**都预热进 Redis，那么"每个 id 都被预热过"这个前提就**偶然成立**了。

我实测验证了这个说法：

```
场景 A：只预热 1 家      →  成功 1/100    ❌
场景 B：预热全部 100 家   →  成功 100/100  ✅
```

**所以这不是"代码永远不会跑"，而是"在特定数据规模下掩盖了问题"** —— 这类 bug 最危险，因为本地测试全绿。

---

## 五、这个问题在生产环境的真实后果

### 5.1 直接后果

| 场景 | 表现 |
|---|---|
| 冷启动（Redis 空） | **所有店铺都报"不存在"**，直到有人手动预热 |
| 新上架店铺 | 除非手动预热，否则永远查不到 |
| `update` 删缓存后 | 该店铺立即"消失"（见 [D-002](./D-002.md) 的连锁反应） |
| 长尾商品（几千万 SKU） | **不可能全量预热**，99% 的页面全挂 |

### 5.2 一个更隐蔽的连锁

`update` 方法的第二步是 `delete(cache:shop:{id})`。删完之后：

```
GET cache:shop:1 → null
→ return null
→ Result.fail("店铺不存在！")   ← 管理员刚更新完，店铺就"消失"了
```

**必须重新跑预热才能恢复。** 等于每次运营改一次店铺信息，这个店铺就下线一次。

---

## 六、四种修复方案（按推荐度排序）

### 方案 A：冷热分层（推荐）

**思路**：按 `cache:shop:{id}` 里**值的结构**判定冷热——预热过的是热点（走逻辑过期），没预热过的是冷数据（走穿透模板）。

**关键设计**：不新增 `hot:shops` 这样的外部标记集合，也不换 key 前缀。判定依据直接取自缓存值本身，因此**只改 `isHotShop` 的方法体**，`queryById` 的调用形式、`RedisConstants`、`update`、`CacheClient` 全部不动。

```java
@Override
// queryById（店铺详情）：按缓存值的结构做冷热分流
//  [冷热判定] isHotShop 嗅探 cache:shop:{id} 里装的是信封还是裸 JSON——不引入外部热点集合
//  [为什么要分流] 逻辑过期模板未命中直接返回 null（前提是已预热）；穿透模板未命中会查库并回填
//  [两个模板共用前缀] 结构判定保证"读到什么结构就交给哪个模板"，不会出现拿裸 JSON 拆信封的 NPE
public Result queryById(Long id) {

    // 三元分流：
    //   true  = 缓存里是信封（预热过的热点）→ 逻辑过期模板（永不删 key + 异步重建，防击穿）
    //   false = key 不存在 / 空值标记 / 裸 JSON（冷数据）→ 穿透模板（未命中查库 + 空值缓存，防穿透）
    // 两个分支的六个参数完全一致，唯一差别是调用哪个模板——分流依据全在 isHotShop 里
    Shop shop = isHotShop(id)
            ? cacheClient.queryWithLogicalExpire(CACHE_SHOP_KEY, id, Shop.class,
                    this::getById, CACHE_SHOP_TTL, TimeUnit.MINUTES)
            : cacheClient.queryWithPassThrough(CACHE_SHOP_KEY, id, Shop.class,
                    this::getById, CACHE_SHOP_TTL, TimeUnit.MINUTES);

    // 只有"确实查不到"才报不存在：穿透模板：库里也没有这条记录（同时写了 "" 空值标记，2min 内不再查库）
    if (shop == null) {
        return Result.fail("店铺不存在！");
    }

    // 能走到这里说明 shop 非 null，三种情况都可能：
    //   ① 缓存新鲜（未逻辑过期）—— 99% 的请求走这条，数据是最新的
    //   ② 缓存已逻辑过期且本次抢到锁 —— 已提交异步重建，本次返回旧值
    //   ③ 缓存已逻辑过期但没抢到锁 —— 别人在重建，本次返回旧值
    //   4.在数据库里面找到了
    // 无论哪种，调用方拿到都是"非空的正确结构"，无需区分
    return Result.ok(shop);
}

/**
 * 判定是否为热点：看缓存里存的是不是 RedisData 信封。
 *     信封 {"data":{...},"expireTime":...}  → 预热过，是热点
 *     裸 JSON / 空值标记 "" / key 不存在     → 冷数据
 */
private boolean isHotShop(Long id) {

    // 主动读一次缓存值：判定依据是"值的结构"，不是"id 在不在某个集合里"
    String json = stringRedisTemplate.opsForValue().get(CACHE_SHOP_KEY + id);

    // null（key 不存在）和 ""（穿透模板写的空值标记）都属于"不是信封" → 冷数据
    // 注意用 isBlank 而不是 == null：空字符串也要落进这个分支
    if (StrUtil.isBlank(json)) {
        return false;
    }

    // 值是 RedisData 信封（含 expireTime 字段）→ 预热过 → 是热点
    // [前提] Shop 实体没有 expireTime 字段，所以裸 JSON 不会被误判
    // [注意] 若将来重命名 RedisData.expireTime，这里会静默失效——信封被当成裸 JSON 交给穿透模板，
    //        toBean 出一个全 null 的 Shop（Hutool 不抛异常），改字段名时记得同步这一行
    return json.contains("\"expireTime\"");
}
```

**为什么这个判定成立**：两种结构互不重叠，四种可能的取值各归其位。

| Redis 里的值 | `isHotShop` | 走哪个模板 | 结果 |
|---|---|---|---|
| `null`（key 不存在） | false | 穿透 | 查库并回填裸 JSON ✅ |
| `""`（空值标记，TTL 2min） | false | 穿透 | 直接返回 null，不查库 ✅ |
| 裸 JSON `{"id":88,...}` | false | 穿透 | `toBean(json, Shop.class)` ✅ |
| 信封 `{"data":{...},"expireTime":...}` | true | 逻辑过期 | 拆信封判过期 ✅ |

`Shop` 实体没有 `expireTime` 字段，所以 `contains("\"expireTime\"")` 不会误判裸 JSON。**每种结构只会被对应的模板消费，NPE 不可能发生。**

**热点由谁指定**：`saveShop2Redis(id, seconds)` 就是"晋升为热点"的入口——预热哪家，哪家就受逻辑过期保护。运营要调整热点，调它即可，不需要额外的集合或标记。

**优点**：
- **只改 `isHotShop` 一个方法体**，不产生"改一行变三处"的连锁
- **不新增 key 前缀**：两个模板共用 `CACHE_SHOP_KEY`，因为结构判定保证了不会串
- **不引入热点集合**：没有 `hot:shops` 的生命周期与重建问题
- 顺手修好连锁问题：`update` 删缓存后，下次查询嗅探到 key 不存在 → 走穿透 → 正常返回新数据，不再报"店铺不存在"
- 与简历里"两种缓存方案都实现了"的叙事完全对齐

**缺点 / 需要知晓的两点**：
- 每个请求多一次 Redis 读（`isHotShop` 读一次，模板内部再读一次）。O(1)，约 0.1ms，可忽略
- `update` 删缓存后，该店铺会降级为冷数据（后续查询写入的是裸 JSON + 30min TTL）。**如需保持热点身份，`update` 后应重新调一次 `saveShop2Redis`**

**⚠️ 前提**：这个判定依赖 `RedisData.expireTime` 这个字段名。若将来改名字段，信封会被误判为裸 JSON，`toBean(json, Shop.class)` 会返回一个全 null 的 `Shop`（Hutool 不抛异常，属静默失败）。改字段名时记得同步这里。

### 方案 B：统一用穿透模板（最简单）

**思路**：放弃击穿防护，全部走 `queryWithPassThrough`。

```java
public Result queryById(Long id) {
    Shop shop = cacheClient.queryWithPassThrough(
            CACHE_SHOP_KEY, id, Shop.class, this::getById, CACHE_SHOP_TTL, TimeUnit.MINUTES);
    return shop == null ? Result.fail("店铺不存在！") : Result.ok(shop);
}
```

**优点**：
- 改一行就完成，零风险
- 冷数据自动填充，无需预热
- 天然防穿透（空值缓存）

**缺点**：
- **失去击穿防护**——热点 key 过期瞬间仍会有并发打库
- 简历里"逻辑过期防击穿"这条要改口

**适用判断**：如果这个项目的定位是"能跑 + 简历素材"，且面试时不深挖击穿，这个方案最划算。**击穿只在一个 key 过期的瞬间发生**，对几十家店的教学项目来说根本不构成问题。

### 方案 C：全量预热（项目现在隐式依赖的，最省事的"修复"）

**思路**：不改代码，只在启动时把**所有**店铺都灌进 Redis。

```java
@PostConstruct
public void warmUpAllShops() {
    List<Shop> all = list();                         // 全量查库
    for (Shop shop : all) {
        saveShop2Redis(shop.getId(), 1800L);         // 逐个预热
    }
    log.info("全量预热完成，共 {} 家", all.size());
}
```

**优点**：
- **零逻辑改动**，逻辑过期方案原封不动
- 击穿防护完整保留
- 冷启动问题彻底消失

**缺点**（这是为什么它只是"权宜之计"）：
- **数据量一涨就崩**：100 家店能全量预热，10 万家店启动要几十秒 + 几百 MB Redis
- **新店仍然查不到**：全量预热只在启动时跑一次，运行期新增的店铺不在缓存里
- 本质上是用"数据量小"换来的，不是真的解决问题
- 内存按店铺数线性增长，Redis 会成为瓶颈

**适用判断**：**如果你只想让它跑起来、不打算深改，这是最现实的选择**——加一个 `@PostConstruct` 全量预热，10 行代码解决 D-001。但你要清楚这是"绕过问题"而非"解决问题"。

### 方案 D：换用「互斥锁版击穿」（另一条合法技术路线）

**思路**：放弃逻辑过期，改用击穿的另一种标准解法——**互斥锁 + 物理 TTL**。

```java
// CacheClient 新增一个方法
public <R, ID> R queryWithMutex(String keyPrefix, ID id, Class<R> type,
                                Function<ID, R> dbFallback, Long time, TimeUnit unit) {
    String key = keyPrefix + id;
    String json = stringRedisTemplate.opsForValue().get(key);

    if (StrUtil.isNotBlank(json)) {
        return JSONUtil.toBean(json, type);
    }
    if (json != null) {          // 空值标记
        return null;
    }

    // 未命中 → 抢锁重建（互斥锁版的核心）
    String lockKey = "lock:shop:" + id;
    boolean isLock = tryLock(lockKey);
    if (!isLock) {
        Thread.sleep(50);        // 没抢到锁 → 短暂等待后重试（这是与逻辑过期的最大区别）
        return queryWithMutex(keyPrefix, id, type, dbFallback, time, unit);
    }

    try {
        // 双重检查：可能别的线程刚重建完
        json = stringRedisTemplate.opsForValue().get(key);
        if (StrUtil.isNotBlank(json)) {
            return JSONUtil.toBean(json, type);
        }
        R r = dbFallback.apply(id);
        if (r == null) {
            stringRedisTemplate.opsForValue().set(key, "", CACHE_NULL_TTL, TimeUnit.MINUTES);
            return null;
        }
        set(key, r, time, unit);
        return r;
    } finally {
        unLock(lockKey);
    }
}
```

**优点**：
- **不依赖预热**：缓存没命中就查库，冷数据天然可用
- 同时解决了穿透（空值缓存）和击穿（互斥锁）
- 是《黑马点评》课程里的另一个标准方案，简历里讲得通

**缺点**：
- **未命中的请求会阻塞等待**（`Thread.sleep`），响应时间变长——这是它的核心代价，跟逻辑过期的"立即返回旧值"是相反的取舍
- 需要线程重试逻辑，实现比逻辑过期稍复杂
- **数据一致性更强但可用性更弱**

**适用判断**：如果面试官追问"逻辑过期返回旧数据能接受吗"，方案 D 就是标准对照答案：**逻辑过期 = 高可用弱一致，互斥锁 = 强一致（可接受延迟）**。两者都写进项目会很有说服力。

---

## 七、五方案对比表

| 维度 | A 冷热分层 | B 统一穿透 | C 全量预热 | D 互斥锁版 | E 未命中回退 ⚠️ |
|---|---|---|---|---|---|
| 改动量 | **小**（只改 `isHotShop` 方法体 + 三元分流） | 极小（改 1 行） | 小（+8 行） | 大（新增方法） | 小（改 4 行） |
| 冷数据可用性 | ✅ | ✅ | ⚠️ 仅启动时 | ✅ | ✅ |
| 新上架店铺可用 | ✅ | ✅ | ❌ 查不到 | ✅ | ✅ |
| 击穿防护 | ✅ 保留 | ❌ 丢失 | ✅ 保留 | ✅ 换方案 | ❌ **失效** |
| 需人工/自动预热 | 仅热点 | 不需要 | 全量 | 不需要 | 不需要 |
| 数据量扩展性 | ✅ 好 | ✅ 好 | ❌ 差 | ✅ 好 | ✅ |
| 未命中时用户等待 | 旧数据/查库一次 | 查库一次 | 无 | **阻塞等待** | 查库一次 |
| 复杂度 | 中 | **低** | 低 | 高 | 低 |
| 简历叙事 | 最强 | 中 | 弱 | **强**（双方案对照） | 弱 |
| 推荐度 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐（权宜） | ⭐⭐⭐⭐ | ⭐ |

### E 为什么是"误区"而不是"方案"

在第六节里我把它列出来，是为了**明确标注这条路走不通**，不是为了让你选：

```java
// ❌ 误区：在逻辑过期模板里加查库兜底
if (StrUtil.isBlank(json)) {
    R r = dbFallback.apply(id);      // ← 冷启动时所有请求同时走到这里
    return r;                        //    这就是击穿的定义本身
}
```

**它把击穿防护彻底废掉了**：如果未命中可以查库，那"缓存永不过期"设计就没有意义了——等于退回成"没有击穿的普通缓存"。

**唯一能让它成立的前提**是"未命中也要抢锁"，但那已经变成方案 D（互斥锁版）了。**所以 E 不是独立方案，是 D 的半成品。**

---

## 八、修复检查清单

若选方案 A（冷热分层）：

- [ ] 只改 `ShopServiceImpl#isHotShop` 方法体：读 `cache:shop:{id}`，`isBlank` 返回 false，否则返回 `json.contains("\"expireTime\"")`
- [ ] `queryById` 加三元分流，两个分支**都传 `CACHE_SHOP_KEY`**（不换前缀）
- [ ] 确认 `Shop` 实体没有 `expireTime` 字段（保证嗅探不误判裸 JSON）
- [ ] 确认 `StrUtil` 已 import（`ShopServiceImpl` 已有）
- [ ] 补测试：未预热 id 能正常返回
- [ ] 补测试：已预热 id 仍走逻辑过期（首次请求拿旧值 + 后台重建）
- [ ] （可选）`update` 删缓存后重新调 `saveShop2Redis`，保住热点身份

若选方案 B（统一穿透）：

- [ ] `queryById` 改调 `queryWithPassThrough`
- [ ] 删除或保留 `queryWithLogicalExpire`（保留作教学对照，注释说明"未被业务调用"）
- [ ] 更新 `README.md` 亮点表第 2 条（"逻辑过期"→"待接入"）
- [ ] 更新 `简历-项目经历.md` 对应 bullet

若选方案 C（全量预热，最快落地）：

- [ ] 新增 `@PostConstruct warmUpAllShops()`，遍历 `list()` 逐个 `saveShop2Redis`
- [ ] 加启动日志：预热了多少家、耗时多久
- [ ] **在 README 注明这是权宜之计**（数据量大时不适用）
- [ ] 记录限制：运行期新增的店铺仍需手动预热

若选方案 D（互斥锁版）：

- [ ] `CacheClient` 新增 `queryWithMutex`（约 30 行）
- [ ] `ShopServiceImpl#queryById` 改调新方法
- [ ] 保留 `queryWithLogicalExpire` 作对照，注释说明两者取舍
- [ ] 压测验证：未命中时的阻塞时间是否可接受

---

## 九、面试怎么讲（这是加分点）

**不要掩饰，直接把它讲成"我看清了边界"：**

> 这个项目的 `queryById` 无条件走逻辑过期模板，而逻辑过期在未命中时是不查库的——因为它假设数据一定预热过。我实测过：库里有 100 家店、只预热 1 家，成功率是 1/100，剩下 99 家全报"店铺不存在"，而且一次 SQL 都没发。
>
> 教学场景能跑，是因为数据量小、把全部店铺都预热了。但生产上商品有几千万个，不可能全预热，所以必须做冷热分层：热点数据走逻辑过期防击穿，长尾商品走穿透模板。项目里 `queryWithPassThrough` 其实已经写好了，只是零调用——正好说明作者知道两者都有用，只是没把判定接起来。
>
> 我落地的方式是**按缓存值的结构做判定**：`cache:shop:{id}` 里是 `RedisData` 信封说明预热过、按热点处理；是裸 JSON 或者 key 不存在就按冷数据处理。这样只需要改 `isHotShop` 一个方法体，不用引入额外的热点集合，两个模板也能继续共用一个 key 前缀——因为结构判定本身保证了"拿裸 JSON 去拆信封"这种 NPE 不可能发生。

**三个可能的追问及回答**：

| 追问 | 回答 |
|---|---|
| 那为什么还要保留逻辑过期？ | 它是"永不过期 + 异步重建"的完整实现，适合确定的热点；一旦有了冷热判定，它就是热点数据的最优解 |
| 冷热怎么判定？ | 看 `cache:shop:{id}` 里的值结构：是 `RedisData` 信封（含 `expireTime`）说明预热过 → 热点；是裸 JSON 或 key 不存在 → 冷数据。不需要额外的热点集合 |
| 两个模板能共用 key 吗？ | **能，前提是按值结构分流。** 混用会 NPE 的根因是"拿裸 JSON 去拆信封"，只要 `isHotShop` 保证结构匹配，同一个 `CACHE_SHOP_KEY` 完全安全。若改成按外部标记（如 `hot:shops` 集合）判定冷热，就必须换前缀，因为那时无法保证结构与标记一致 |

---

## 十、延伸阅读

- **关联缺陷**：[D-002](./D-002.md)（`update` 脏缓存窗口）、[D-008](./D-008.md)（`saveShop2Redis` 未判空）、[D-014](./D-014.md)（语义混用）、[D-019](./D-019.md)（Redis 启动硬依赖）
- **相关类**：[ShopServiceImpl.java](../../src/main/java/com/hmdp/service/impl/ShopServiceImpl.java) / [CacheClient.java](../../src/main/java/com/hmdp/utils/CacheClient.java)
- **概念背景**：缓存穿透 vs 缓存击穿 vs 缓存雪崩；逻辑过期的前提条件；Cache Aside

---

> 返回 [缺陷总览](./README.md)
