# Java 项目怎么"实测"（探针规范）

## 核心原则

**能跑就别推演。** 一段 console 输出比十段推理有说服力。

但 Java 项目常常依赖 Spring/Redis/MySQL，直接跑应用太重。解法是**写一个独立的探针程序**：

- 不启动 Spring 上下文
- 不连真实中间件（用内存 Map 冒充）
- 单个 `main` 方法，`javac` + `java` 两条命令就能跑

---

## 三种探针形态

### 形态 A：纯内存模拟（最常用）

**适用**：逻辑推演类问题（缓存策略、并发时序、状态机）

**关键技术**：用 `ConcurrentHashMap` / `LinkedHashMap` 冒充 Redis，用固定的 `Map` 冒充数据库表。

```java
public class HotColdProbe {
    // 假的 Redis
    static final Map<String, String> REDIS = new HashMap<>();
    // 假的 MySQL
    static final Map<Long, Shop> DB = new LinkedHashMap<>();
    static int DB_QUERIES = 0;   // 统计查库次数

    // 复刻被测方法的骨架（逐行照抄，只替换外部依赖）
    static Shop queryWithLogicalExpire(String keyPrefix, Long id) {
        String key = keyPrefix + id;
        String json = REDIS.get(key);
        if (StrUtil.isBlank(json)) return null;      // ← 未命中不查库
        // ... 逐行复刻
    }

    static Shop getById(Long id) {
        DB_QUERIES++;                                 // 计数：证明"没查库"
        return DB.get(id);
    }

    public static void main(String[] args) {
        // 造数据：100 家店，只预热 1 家
        for (long i = 1; i <= 100; i++) DB.put(i, new Shop().setId(i).setName("店-" + i));
        warmUp(1L);

        // 跑 100 次查询
        int fail = 0;
        for (long i = 1; i <= 100; i++) {
            if (queryById(i).equals("不存在")) fail++;
        }
        System.out.println("失败数 = " + fail + " / 100  查库次数 = " + DB_QUERIES);
    }
}
```

**运行**：
```bash
javac -encoding UTF-8 -d . _probes/D-001-xxx.java
java -Dfile.encoding=UTF-8 -cp . D001Xxx
```

**⚠ 中文乱码**：Windows 上必须加 `-Dfile.encoding=UTF-8`，文件本身用 UTF-8 无 BOM 保存。

### 形态 B：JDBC 直连真库

**适用**：需要验证真实 SQL 行为（`ORDER BY FIELD`、隔离级别、索引命中）

```java
public class SqlProbe {
    public static void main(String[] args) {
        String url = "jdbc:mysql://127.0.0.1:3306/dbname?useSSL=false&serverTimezone=UTC";
        try (Connection c = DriverManager.getConnection(url, "root", "password")) {
            // 直接跑 SQL 看结果
        } catch (SQLException e) {
            System.out.println("连不上：" + e.getMessage());
        }
    }
}
```

**从项目读连接串**：优先读 `application.yaml`/`application.properties`，不要自己猜密码。

**⚠ 密码可能已改**：连不上就明确说"数据库密码验证失败"，不要瞎试。

### 形态 C：直接复用项目 classes

**适用**：要验证的是项目自己的工具类（如 `CacheClient` 的纯逻辑部分）

```bash
# 先构建 classpath
mvn -o -q dependency:build-classpath -Dmdep.outputFile=target/cp.txt
# 编译探针，把项目 classes 加进去
javac -encoding UTF-8 -cp "$(cat target/cp.txt);target/classes" -d . Probe.java
```

**陷阱**：一旦探针里出现 `@Resource` / `@Autowired` 字段，就必须起 Spring —— 这时**退回形态 A**，手工 new 并用反射塞依赖，或者干脆把被测逻辑抄进探针。

---

## 分语言/框架的验证小抄

| 要验证什么 | Java 怎么验 |
|---|---|
| 方法签名/继承链 | `javap -p -cp <jar> <FQCN>` |
| 某方法是否被 override | `javap -p <子类>` 看有没有同名方法 |
| 注解是否生效 | 读字节码 `javap -v`，或写探针反射读 `getAnnotation` |
| Redis 行为 | 内存 Map 模拟，或 `redis-cli` 直接敲 |
| MySQL 行为 | JDBC 探针，或 `mysql -e "SQL"` |
| 并发时序 | `CountDownLatch` + 固定线程池，让 N 个线程同时起跑 |
| 内存占用 | 算数（每个 entry 多少字节 × 条数），或 `Runtime.totalMemory()-freeMemory()` |

---

## 探针代码的质量要求

### 必须做

1. **输出带统计**，不是单条打印
   ```java
   System.out.println("成功 = " + ok + " / " + total + "，查库 = " + dbQueries + " 次");
   ```
2. **有对照实验**（如果可能）
   ```
   方案A跑一遍 → 99/100 失败
   方案B跑一遍 → 100/100 成功
   ```
   对照组是最有说服力的证据。
3. **打印关键中间状态**
   ```java
   System.out.println("MySQL库存=" + db + ", Redis库存=" + redis + ", 订单数=" + orders.size());
   ```

### 不许做

1. ❌ 只贴一段输出却不给源码 —— 别人无法复现
2. ❌ 声称"实测"但其实是手写的一段假输出
3. ❌ 探针里改了项目源码（**本 skill 禁止改任何 `src/` 下的文件**）

---

## 输出格式（贴进文档时）

````markdown
## 三、证据

[实测] 用内存 Map 冒充 Redis/MySQL，复刻 `queryById` 的完整骨架。
探针源码：[`_probes/D-001-hot-cold.java`](./_probes/D-001-hot-cold.java)

运行结果：

```
════════════════════════════════════════
 场景：库里有 100 家店，但只预热了 1 家
════════════════════════════════════════
查询成功 = 1 家
返回"店铺不存在" = 99 家   ← 它们在数据库里明明都存在
查失败的 99 次，一次数据库都没查（0 次 SQL）
```

对照实验（换成 `queryWithPassThrough`）：

```
查询成功 = 100 / 100
```

→ 同一份数据，两个模板的结果从 1/100 变成 100/100。
````

---

## 如果实在跑不起来

诚实标注，不要伪装：

```markdown
## 三、证据

[推断] 本机 Redis 未启动（6379 未监听），无法实测。以下结论基于静态分析：

1. `XxxService:123` 未判空 → `null` 会传入 `Yyy` → 触发 NPE
2. 对照 `ZzzService:45` 的同类逻辑，那里做了判空

**未验证项**：实际触发频率、并发下的表现。
**建议**：Redis 起来后跑 `_probes/` 下的 `D-NNN-xxx.java` 确认。
```
