# Python 项目怎么"实测"（探针规范）

## 核心原则

Python 的探针**比 Java 更轻**——不需要编译，一个文件、一条 `python xxx.py` 就能跑。

同样禁止：改项目源码、假装跑过。

---

## 三种探针形态

### 形态 A：单文件模拟（最常用）

**适用**：逻辑推演、状态机、降级策略

```python
# _probes/D-030-cache-fallback.py
"""验证：未命中的缓存策略会导致多少请求打到数据库"""

# 假的 Redis
redis = {}
# 假的 MySQL
db = {i: f"店-{i}" for i in range(1, 101)}


def query_with_no_fallback(key_prefix: str, id: int):
    """复刻被测逻辑：未命中直接返回 None，不查库"""
    key = f"{key_prefix}{id}"
    cached = redis.get(key)
    if cached is None:
        return None          # ← 问题所在
    return cached


def query_with_fallback(key_prefix: str, id: int):
    """对照：未命中就查库"""
    key = f"{key_prefix}{id}"
    cached = redis.get(key)
    if cached is not None:
        return cached
    row = db.get(id)
    if row:
        redis[key] = row
    return row


def main():
    redis["shop:1"] = "店-1"          # 只预热 1 号

    fail = sum(1 for i in range(1, 101)
               if query_with_no_fallback("shop:", i) is None)
    print(f"[方案A] 失败 = {fail} / 100")

    fail2 = sum(1 for i in range(1, 101)
                if query_with_fallback("shop:", i) is None)
    print(f"[方案B] 失败 = {fail2} / 100")


if __name__ == "__main__":
    main()
```

**运行**：`python _probes/D-030-cache-fallback.py`

### 形态 B：pytest 单文件

**适用**：多个断言、需要参数化

```python
# _probes/test_D-030.py
import pytest


def make_client():
    ...  # 构造被测对象


class TestCacheFallback:

    @pytest.mark.parametrize("warm_up_ids,expected_fail", [
        ([1], 99),
        (list(range(1, 101)), 0),
    ])
    def test_hit_rate(self, warm_up_ids, expected_fail):
        client = make_client()
        for i in warm_up_ids:
            client.warm(i)
        fails = sum(1 for i in range(1, 101) if client.get(i) is None)
        assert fails == expected_fail
```

**运行**：`pytest _probes/test_D-030.py -v`

**⚠ 不要放 `tests/`**：项目的 `tests/` 有自己的约定，探针放 `_probes/` 避免干扰。

### 形态 C：直接 import 项目模块

**适用**：验证项目自己的纯函数（无框架依赖）

```python
# _probes/D-031-verify-util.py
import sys
sys.path.insert(0, ".")          # 让项目根可 import

from myproject.utils.cache import build_key   # ← 项目里的函数

print(build_key("shop:", 1))     # 直接验证
```

**陷阱**：如果被 import 的模块顶层就初始化了 DB/Redis 连接，会失败。
这时改用**形态 A**：把逻辑抄进探针。

---

## Python 特有的验证技巧

| 要验证什么 | 怎么做 |
|---|---|
| 函数返回值 | `python -c "from x import f; print(f(...))"` |
| 装饰器是否生效 | 反射 `getattr(f, '__wrapped__', None)`，看有没有被 wrap |
| 类属性/MRO | `XxxClass.__mro__`、`vars(XxxClass)` |
| 有没有抛异常 | `python -c "..." ` 直接看 traceback |
| 并发竞态 | `threading.Thread` + `threading.Barrier(n)` 让 N 个线程同时起跑 |
| 内存占用 | `sys.getsizeof(obj)`；容器用 `size × item_size` 估算 |
| 时间/性能 | `time.perf_counter()` 包住被测段，循环 1000 次取平均 |

### 并发探针模板

```python
import threading

barrier = threading.Barrier(20)      # 20 个线程同时起跑
results = []


def worker():
    barrier.wait()                   # ← 所有线程在这里对齐
    results.append(critical_section())


threads = [threading.Thread(target=worker) for _ in range(20)]
for t in threads:
    t.start()
for t in threads:
    t.join()

print(f"20 并发下，重复写入 {len(results) - len(set(results))} 次")
```

---

## 探针代码的质量要求

### 必须做

1. **输出带统计**
   ```python
   print(f"成功 {ok}/{total}，查库 {db_calls} 次")
   ```

2. **有对照实验**（最强证据）
   ```
   [方案A 逻辑过期] 失败 99/100，查库 0 次
   [方案B 穿透模板] 失败 0/100，查库 100 次
   ```

3. **打印关键中间状态**
   ```python
   print(f"db_stock={db_stock}, redis_stock={redis_stock}, orders={len(orders)}")
   ```

4. **顶部写 docstring 说明验证什么**
   ```python
   """验证：D-030 未命中不查库导致 99% 请求报"不存在" """
   ```

### 不许做

1. ❌ 只贴输出不给源码
2. ❌ 声称"实测"其实是手写的假输出
3. ❌ 探针里改项目源码
4. ❌ 依赖项目环境（虚拟环境、环境变量）却没写清楚

---

## 输出格式（贴进文档时）

````markdown
## 三、证据

[实测] 用 dict 冒充 Redis/MySQL，复刻未命中逻辑。
探针源码：[`_probes/D-030-cache-fallback.py`](./_probes/D-030-cache-fallback.py)

运行结果（`python _probes/D-030-cache-fallback.py`）：

```
[方案A 无兜底] 失败 = 99 / 100
[方案B 有兜底] 失败 = 0 / 100
```

→ 同一份数据，兜底与否的结果从 99% 失败变成 0% 失败。
````

---

## 如果实在跑不起来

诚实标注：

```markdown
## 三、证据

[推断] 本机未装 Redis 客户端库（`redis` 未安装），无法实测。以下基于静态分析：

1. `services/order.py:88` 的 `except:` 吞掉了所有异常 → 订单状态不更新
2. 对照 `services/pay.py:120` 的同类逻辑，那里用 `except ValueError:` 精确捕获

**未验证项**：实际触发频率。
**建议**：`pip install redis` 后跑 `_probes/D-030-xxx.py`。
```

---

## 常用命令速查

```bash
# 单文件脚本
python _probes/D-030-xxx.py

# 内联验证
python -c "from x import f; print(f(1))"

# pytest
pytest _probes/test_D-030.py -v

# 带环境变量
PYTHONUTF8=1 python _probes/xxx.py     # Windows 中文乱码时

# 看耗时
python -m timeit -s "from x import f" "f()"
```

**⚠ Windows 中文乱码**：`chcp 65001` 或设 `PYTHONUTF8=1`，文件存 UTF-8。
