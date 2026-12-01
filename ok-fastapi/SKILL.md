---
name: ok-fastapi
description: 在编写、修改、重构或审查 FastAPI 应用与接口时使用，遵循统一的项目结构、路由与数据模型、依赖注入及异步测试约定。
---

## 项目与模块组织

- 按业务领域划分包（如 `users/`、`orders/`），每个领域按需包含 `router.py`、`schemas.py`、`service.py`、`dependencies.py`、`exceptions.py`；跨领域共享的基础设施放在 `core/` 或根模块。
- 使用应用工厂 `create_app()` 创建 `FastAPI` 实例；连接池、`httpx.AsyncClient` 等共享资源在 `lifespan`（`@asynccontextmanager`）中初始化与释放，挂载到 `app.state` 并通过依赖函数读取。
- 配置通过 `pydantic-settings` 的 `BaseSettings` 加载与校验，使用 `SettingsConfigDict` 配置环境变量前缀、`env_file` 等内置项；接入 TOML/YAML 等文件源、自定义配置源或调整优先级时，重写 `settings_customise_sources()`。

## 路由与异步边界

- 使用异步库的路由和依赖定义为 `async def`；包含同步阻塞 I/O 的路由和依赖定义为 `def`（由 FastAPI 在线程池中执行），或在 `async def` 中通过 `asyncio.to_thread` 执行。CPU 密集型计算交给独立进程或任务队列。
- 路由函数只负责接收参数、调用 `service` 并返回结果；业务逻辑与跨模块调用放在 `service.py`。
- 路径、查询、请求头、Cookie 参数分别使用 `Annotated` 搭配 `Path(...)`、`Query(...)`、`Header(...)`、`Cookie(...)` 声明来源与约束。

## 数据模型（Pydantic v2）

- 定义项目统一的 `BaseSchema(BaseModel)` 基类，集中配置 `model_config = ConfigDict(...)`。
- 按读写场景拆分 Schema（如 `UserCreate`、`UserUpdate`、`UserRead`），输入与输出模型分离；数据库或内部模型转换为输出 Schema 后再返回。
- 字段约束写在 `Annotated[T, Field(...)]` 中，默认值写在 `=` 右侧（可变默认值用 `= Field(default_factory=...)`）。
- 局部更新用 `model_dump(exclude_unset=True)` 只提取客户端实际传入的字段；不允许置空的字段需额外拦截显式传入的 `None`。

```python
from typing import Annotated

from pydantic import BaseModel, ConfigDict, Field


class BaseSchema(BaseModel):
    model_config = ConfigDict(from_attributes=True)


class UserUpdate(BaseSchema):
    display_name: Annotated[str | None, Field(min_length=1, max_length=50)] = None


UserUpdate.model_validate({}).model_dump(exclude_unset=True)  # {}
UserUpdate.model_validate({"display_name": None}).model_dump(exclude_unset=True)
# {"display_name": None}
```

## 依赖注入

- 使用 `Annotated` 定义可复用的依赖类型别名（如 `CurrentUser = Annotated[UserRead, Depends(get_current_user)]`），函数签名直接引用别名。
- 资源查询、权限校验和请求上下文解析封装为依赖函数；多个依赖需要同一数据时通过子依赖注入，复用同一请求内的缓存结果。
- 需要释放的资源依赖使用 `yield` 管理生命周期，清理逻辑放在 `finally` 或上下文管理器中。

```python
from typing import Annotated

from fastapi import Depends

from users.schemas import UserRead


async def get_current_user(token: Annotated[str, Depends(parse_bearer_token)]) -> UserRead:
    return await verify_user_token(token)


CurrentUser = Annotated[UserRead, Depends(get_current_user)]
```

## 错误处理与后台任务

- `service` 层抛出自定义业务异常（如 `UserNotFoundError`），由 `@app.exception_handler` 统一转为 HTTP 响应；`HTTPException` 只在路由和依赖函数中使用。
- 轻量且允许丢失的收尾工作（如发通知、删临时文件）使用 `BackgroundTasks`；耗时、需重试或不能丢失的任务交给独立任务队列。

## 测试

- 异步接口测试标记 `@pytest.mark.anyio`，用 `LifespanManager` 触发应用生命周期，并通过 `AsyncClient` 配合 `ASGITransport` 发送请求。
- 外部服务与认证等依赖通过 `app.dependency_overrides` 替换，用例结束后清理覆盖项。

```python
from collections.abc import AsyncIterator

import pytest
from asgi_lifespan import LifespanManager
from httpx import ASGITransport, AsyncClient

from main import create_app


@pytest.fixture
async def client() -> AsyncIterator[AsyncClient]:
    app = create_app()
    async with LifespanManager(app) as manager:
        transport = ASGITransport(app=manager.app)
        async with AsyncClient(transport=transport, base_url="http://test") as async_client:
            yield async_client


@pytest.mark.anyio
async def test_health(client: AsyncClient) -> None:
    response = await client.get("/health")
    assert response.status_code == 200
```
