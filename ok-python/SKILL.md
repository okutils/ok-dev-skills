---
name: ok-python
description: 在编写、修改、重构或审查 Python 代码时使用，遵循统一的命名、代码组织、类型注解、错误处理及并发约定。
---

## 命名

- 变量和参数使用完整含义的名称，推导式与 lambda 同样适用，如 `[user.name for user in users]`；基类以 `Base` 开头。
- 未使用的参数保留名称并添加 `_` 前缀，如 `_request`。
- 布尔变量、参数、属性和判断函数使用正向的 `is`、`has`、`can`、`should`、`will` 前缀，如 `is_ready`、`has_items`；重写已有接口时沿用原名称。
- 常量定义在模块级，使用 UPPER_SNAKE_CASE。
- 外部协议使用数值时长时，名称包含单位，如 `interval_millis`。

## 代码组织

- 导入固定分为标准库、其他所有包两组，组间留空行。
- 相对导入仅用于同一级或下一级目录；访问上级目录使用绝对导入。目标已由包的 `__init__.py` 导出时直接从该包导入，如从 `famvc.base` 导入已导出的 `BaseEntity`，使用 `from famvc.base import BaseEntity`。
- 一个模块只负责一个主要职责；高度相关的类可放在一起。
- 公共函数和方法优先，其余按大致调用顺序排列，工具函数放在文件末尾。
- 布尔参数和含义不明显的可选参数使用仅关键字参数，如 `def connect(host: str, *, is_local: bool = False)`。

## 类型与初始化

- 公共函数、方法明确写出参数和返回值类型；内部局部变量依赖推断。
- 函数类型的参数或返回值先命名，如 `Callback = Callable[[str], None]`。
- 固定结构的数据使用 `dataclass`；外部输入在接入处校验，校验后的字典结构使用 `TypedDict`；接口约束使用 `Protocol`。
- 保存传入的列表、字典或返回内部集合时使用副本，或返回 `tuple`、`frozenset` 等不可变容器；嵌套可变数据按隔离需求复制。
- 可变状态和可替换依赖通过构造函数传入，如注入时钟函数。
- `None` 表示明确设为空值，未提供的值使用哨兵对象区分。

```python
# Python 3.10+
class _Unset:
    pass


UNSET = _Unset()


def update_user(user_id: str, *, display_name: str | None | _Unset = UNSET) -> None:
    if isinstance(display_name, _Unset):
        return
    _save_display_name(user_id, display_name)
```

## 枚举

- 继承 `StrEnum`（Python 3.11+）或 `IntEnum`，每个成员显式赋值。
- 先校验协议输入类型，再构造枚举；类型合法但未识别的值由 `_missing_` 映射为 `UNKNOWN`。例如协议只接受整数时，在构造前用 `type(value) is int` 检查。

```python
from enum import IntEnum


class Type(IntEnum):
    UNKNOWN = -1
    DIRECTORY = 0
    ITEM = 1

    @classmethod
    def _missing_(cls, _value: object) -> "Type":
        return cls.UNKNOWN
```

## 业务状态

同一时刻只能处于一种状态的数据，每种状态定义一个 `dataclass` 并组成联合类型。使用 `match`（Python 3.10+）处理状态，末尾用 `assert_never`（标准库需 Python 3.11+）让静态类型检查器验证穷尽。

```python
from dataclasses import dataclass
from typing import assert_never


@dataclass(frozen=True)
class Loading:
    pass


@dataclass(frozen=True)
class Success:
    data: str


@dataclass(frozen=True)
class Failure:
    error: Exception


LoadState = Loading | Success | Failure


def render(state: LoadState) -> str:
    match state:
        case Loading():
            return "loading"
        case Success(data=data):
            return data
        case Failure(error=error):
            return str(error)
        case _:
            assert_never(state)
```

## 控制流与错误处理

- 分支使用提前返回或 `match`。
- 转换异常时使用 `raise ... from error` 补充出错操作，如 `raise ConfigError("read config") from error`；日志由最终处理错误的代码记录一次。
- 模块内的自定义异常继承同一个基类。
- 对外承诺抛出的异常写入公共 API 文档并测试。
- 启动、运行及清理放在 `main()` 中，`sys.exit` 只在入口调用一次。

## 并发

- 一项失败就应取消其余任务时，用 `asyncio.TaskGroup`（Python 3.11+）；各项独立执行并逐项处理成败时，用 `asyncio.gather(..., return_exceptions=True)`。
- 后台任务由调用方显式启动，持有任务引用并处理异常；停止时调用 `task.cancel()` 请求取消并 `await task` 等待退出。

## 字符串

- 多行长字符串使用字符串列表按行组织，通过 `"\n".join(...)` 合并。
- 将 `object`、`Any`、动态 JSON 等宽泛类型的值转为字符串时，先收窄类型并提取所需字段；需要完整内容时，对 JSON 可编码的数据使用 `json.dumps`，自定义对象先转成约定结构。
