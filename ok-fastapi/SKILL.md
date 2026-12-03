---
name: ok-fastapi
description: 在编写、修改、重构或审查 FastAPI 应用与接口时使用，遵循统一的项目结构、路由与依赖、数据模型及异步测试约定。
---

## 项目与模块组织

- 按业务领域划分包（如 `users/`、`orders/`），每个领域按需包含 `router.py`、`schemas.py`、`service.py`、`dependencies.py`、`exceptions.py`；跨领域共享的基础设施放在 `core/` 或根模块。
- 使用应用工厂 `create_app()` 创建 `FastAPI` 实例；连接池、`httpx.AsyncClient` 等共享资源在 `lifespan`（`@asynccontextmanager`）中初始化与释放，挂载到 `app.state` 并通过依赖函数读取。
- 配置通过 `pydantic-settings` 的 `BaseSettings` 加载与校验，使用 `SettingsConfigDict` 配置环境变量前缀、`env_file` 等项。

## 路由、依赖与错误处理

- 路由函数只负责接收参数、调用 `service` 并返回结果；业务逻辑与跨模块调用放在 `service.py`。
- 路由参数约束统一使用 `Annotated` 搭配 `Path(...)`、`Query(...)`、`Header(...)`、`Cookie(...)` 声明。
- 可复用的依赖定义为 `Annotated` 类型别名（如 `CurrentUser = Annotated[UserRead, Depends(get_current_user)]`），函数签名直接引用别名。
- `service` 层抛出自定义业务异常（如 `UserNotFoundError`），由 `@app.exception_handler` 统一转为 HTTP 响应；`HTTPException` 只在路由和依赖函数中使用。

## 数据模型（Pydantic v2）

- 定义项目统一的 `BaseSchema(BaseModel)` 基类，集中配置 `model_config = ConfigDict(...)`。
- 按读写场景拆分 Schema（如 `UserCreate`、`UserUpdate`、`UserRead`），输入与输出模型分离；数据库或内部模型转换为输出 Schema 后再返回。
- 字段约束写在 `Annotated[T, Field(...)]` 中，默认值写在 `=` 右侧。
- 局部更新用 `model_dump(exclude_unset=True)` 只提取客户端实际传入的字段；不允许置空的字段需额外拦截显式传入的 `None`。

```python
from typing import Annotated

from pydantic import BaseModel, ConfigDict, Field


class BaseSchema(BaseModel):
    model_config = ConfigDict(from_attributes=True)


class UserUpdate(BaseSchema):
    display_name: Annotated[str | None, Field(min_length=1, max_length=50)] = None
```

## 测试

- 异步接口测试标记 `@pytest.mark.anyio`，用 `LifespanManager` 触发应用生命周期，并通过 `AsyncClient` 配合 `ASGITransport` 发送请求。
