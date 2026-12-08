# 我的缺陷 #001 · Controller 层直接写数据库查询逻辑，违反分层规范

| 项 | 值 |
|---|---|
| **发现人** | 我（2026-12-01） |
| **严重度** | 🟢 轻微（不影响功能，属于架构规范问题） |
| **类型** | 设计缺陷 |
| **位置** | `src/main/java/com/hmdp/controller/ShopController.java:94-104` |
| **状态** | ⬜ 待修 |

---

## 一、我发现了什么

`queryShopByName`（名称模糊搜索）走的是**「Controller 直接拼查询」**路线，而同一个类里其他 4 个接口都是标准转发：

```java
// ShopController.java:94-104
@GetMapping("/of/name")
public Result queryShopByName(
        @RequestParam(value = "name", required = false) String name,
        @RequestParam(value = "current", defaultValue = "1") Integer current
) {
    // 根据类型分页查询
    Page<Shop> page = shopService.query()          // ← Controller 里直接构造查询
            .like(StrUtil.isNotBlank(name), "name", name)
            .page(new Page<>(current, SystemConstants.MAX_PAGE_SIZE));
    // 返回数据
    return Result.ok(page.getRecords());
}
```

**对比同一个类里的其他方法**：

| 方法 | 写法 |
|---|---|
| `queryShopById` | `return shopService.queryById(id);` ✅ 一行转发 |
| `saveShop` | `shopService.save(shop);` ✅ |
| `updateShop` | `return shopService.update(shop);` ✅ |
| `queryShopByType` | `return shopService.queryShopByType(...);` ✅ |
| **`queryShopByName`** | **直接构造 `Page` + `query().like().page()`** ❌ |

**同一个类里，5 个方法有 1 个不守规矩。**

---

## 二、为什么这是问题

### 2.1 分层职责被破坏

标准三层架构的约定：

```
Controller  只做：参数接收、参数校验、调用 Service、包装返回值
Service     只做：业务逻辑、事务边界、编排
Mapper      只做：SQL
```

`queryShopByName` 把「构造 WHERE 条件 + 构造分页对象 + 决定查询哪张表」这些**数据访问决策**放进了 Controller。

### 2.2 具体危害（不是空谈规范）

| 危害 | 说明 |
|---|---|
| **无法复用** | 以后 App 端、管理后台、定时任务都要按名称搜店铺 → 只能复制这段逻辑 |
| **无法加事务/缓存** | `@Transactional`、缓存注解都写在 Service 层；Controller 里的查询加不上 |
| **无法统一加限流/审计** | 需要按业务方法切面时，Service 方法是一次性入口，Controller 里现拼的查询不是 |
| **测试成本高** | 要验证"模糊搜索的 SQL 对不对"，得启动 Spring MVC 调接口；Service 方法可以直接单元测试 |
| **命名空间混淆** | `shopService.query()` 返回的是 MyBatis-Plus 的 `QueryChainWrapper`，不是业务方法——Controller 层突然要懂 MP API |

### 2.3 违反了它自己写的注释

`ShopController` 类头注释（第 8-14 行）明确写着：

```java
// ShopController（商铺接口层）—— 店铺浏览三端点，全部白名单（游客可逛）。
// ...
```

而 `BlogController` 的注释更直接（第 126 行）：

```java
// [两个直查端点] queryMyBlog / queryBlogByUserId 是纯 MP 分页：业务太薄不值得下沉 Service
```

**也就是说：作者知道自己这么做了，并给了理由——「业务太薄」。**

---

## 三、这个理由成立吗

「业务太薄不值得下沉」——**部分成立，但不该成为常态**，理由有三：

### 理由一：薄不薄会变

今天只是 `like name` 分页。明天产品说：
- "搜索要排除已下架店铺"（+ `eq status`）
- "要按距离/评分排序"（+ `orderBy`）
- "要记录搜索关键词用于推荐"（+ 埋点）

**每加一条，Controller 里的代码就长一截。** 等它长到 30 行时，你已经不敢搬了（要改 Controller 和接口签名）。

### 理由二：成本不对称

下沉 Service 的成本：**新建一个方法签名，5 行代码**。
不下沉的长期成本：上面 2.2 里那 5 条危害。

**"薄"不是不下沉的理由，"改起来贵"才是——而这里改起来很便宜。**

### 理由三：一致性 > 局部最优

一个类里 4 个方法转发、1 个方法不转发，**读代码的人会疑惑**："这里为什么不走 Service？是不是有特殊原因？"

**维护者需要读完全部 5 个方法才能确认"只是随手下写的"。**

---

## 四、连带发现（核对时额外看到的）

### 4.1 同类问题不止这一处

| 位置 | 代码 | 说明 |
|---|---|---|
| `ShopController.java:100` | `shopService.query().like(...)` | 本次缺陷 |
| `BlogController.java:64-65` | `blogService.query().eq("user_id", ...)` | `queryMyBlog` |
| `BlogController.java:109-110` | `blogService.query().eq("user_id", ...)` | `queryBlogByUserId` |

**全项目 3 处。**

### 4.2 更严重的：同一 Controller 内分页大小不一致

| 接口 | 用的常量 | 值 | 实际返回 |
|---|---|---|---|
| `GET /shop/of/type` | `DEFAULT_PAGE_SIZE` | **5** | 每页 5 条 |
| `GET /shop/of/name` | `MAX_PAGE_SIZE` | **10** | 每页 10 条 |

**同一个「查店铺列表」的两个接口，一个每页 5 条、一个每页 10 条。**

两件事在同一个 `ShopController` 里，而 `queryShopByType` 的 5 条是写在 **Service 层**的——**Controller 层看不到 Service 用的是什么分页大小，所以两次调用用了两个不同的常量**。

**这恰恰证明了分层的价值：如果两个方法都在 Service 层，改一次常量就统一了。**

---

## 五、怎么修

### 修法一：下沉到 Service（推荐）

**`IShopService` 新增接口**：

```java
Result queryByName(String name, Integer current);
```

**`ShopServiceImpl` 实现**：

```java
@Override
public Result queryByName(String name, Integer current) {
    // 名称模糊搜索：name 为空时自动退化为"查全部"
    Page<Shop> page = query()
            .like(StrUtil.isNotBlank(name), "name", name)
            .page(new Page<>(current, SystemConstants.DEFAULT_PAGE_SIZE));

    // 顺带返回 total：前端才能知道总页数（当前实现丢弃了 total）
    return Result.ok(page.getRecords(), page.getTotal());
}
```

**`ShopController` 改回转发**：

```java
@GetMapping("/of/name")
public Result queryShopByName(
        @RequestParam(value = "name", required = false) String name,
        @RequestParam(value = "current", defaultValue = "1") Integer current
) {
    return shopService.queryByName(name, current);
}
```

**顺带解决两件事**：
- 分页常量统一成 `DEFAULT_PAGE_SIZE`
- 把丢弃的 `total` 返回给前端（`Result` 已经有 `total` 字段）

### 修法二：只统一下分页常量（最小改动）

如果不想动分层，至少让两个接口用同一个常量：

```java
// ShopController.java:102
.page(new Page<>(current, SystemConstants.DEFAULT_PAGE_SIZE));   // MAX → DEFAULT
```

**但这只是治标。**

### 修法三：接受它，但在注释里写明白

保持现状，但把注释改成能站得住的版本：

```java
// [分层说明] 本端点直接使用 MP 链式查询，未下沉 Service：
//   原因：逻辑仅为 name LIKE + 分页，无事务、无缓存、无其他编排需求。
//   若未来加入 排序/状态过滤/搜索埋点，须立即下沉到 IShopService。
```

**这是最廉价的方案**——成本一行注释，收益是消除"为什么不走 Service"的疑惑。

---

## 六、我的判断（自评）

| 维度 | 评价 |
|---|---|
| 我发现的这条本身 | ✅ 成立，是真实的架构缺陷 |
| 严重度 | 🟢 轻微——不影响功能，不改也能跑 |
| 但**延伸发现**（分页常量不一致） | 🟡 中等——用户可见的行为不一致 |
| 修复成本 | 低（下沉约 10 分钟） |

**结论**：**值得记录，优先级排在功能 bug 之后**，但如果顺手修，10 分钟能一并解决"分层"和"分页不一致"两个问题。

---

## 七、面试怎么讲这一条

> 项目里 `ShopController` 有 5 个端点，4 个是标准的一行转发，但 `queryShopByName` 直接在 Controller 层用 MyBatis-Plus 的链式查询拼了 `Page` 和 `like` 条件。
>
> 作者在注释里标记了"业务太薄不值得下沉 Service"，这个判断当时成立，但有两个问题：一是薄会变厚，加个排序或状态过滤就得搬；二是它导致了实际的不一致——同一个 Controller 里，`/shop/of/type` 用 `DEFAULT_PAGE_SIZE=5`、`/shop/of/name` 用 `MAX_PAGE_SIZE=10`，因为前者在 Service 层、后者在 Controller 层，Controller 看不到 Service 用的什么常量。
>
> 我把这个当成"分层不只是规范，还影响可维护性"的具体例子。

---

## 八、待办

- [ ] `IShopService` 新增 `queryByName(String name, Integer current)`
- [ ] `ShopServiceImpl` 实现，使用 `DEFAULT_PAGE_SIZE`，返回 `total`
- [ ] `ShopController.queryShopByName` 改回一行转发
- [ ] 顺带处理 `BlogController` 同样 2 处
- [ ] 全项目检查 `MAX_PAGE_SIZE` / `DEFAULT_PAGE_SIZE` 使用是否一致

---

> 返回 [我的缺陷索引](../README.md)
