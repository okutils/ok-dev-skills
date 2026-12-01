---
name: ok-sqlalchemy
description: 在编写、修改、重构或审查 SQLAlchemy 模型与数据库访问代码时使用，遵循统一的 2.0 声明式建模、约束命名、批量操作及会话生命周期约定。
---

## 模型与约束命名

- 实体模型继承 `DeclarativeBase`，字段统一使用 `Mapped[T]` 与 `mapped_column(...)` 声明。
- 实体类名以 `Entity` 结尾（如 `FooEntity`）；多对多等关联表同样定义为实体类。
- 每个实体类显式声明 `__tablename__`，不在基类或 Mixin 中通过 `declared_attr` 自动推导表名。
- 在 `DeclarativeBase` 的 `MetaData` 中显式配置 `naming_convention` 统一索引与约束命名；使用 `ck` 模板的 `%(constraint_name)s` 时，`CheckConstraint` 必须显式传入短名称 `name`。

## 字段与默认值

- 所有 `mapped_column(...)`（包括主键列）均显式声明 `nullable=True` 或 `nullable=False`。
- 布尔开关、状态位等具有稳定默认语义的字段显式声明 `server_default`；字面量常量统一使用 `text(...)` 包裹。

```python
from sqlalchemy import BIGINT, BOOLEAN, SMALLINT, VARCHAR, CheckConstraint, MetaData, text
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

NAMING_CONVENTION = {
    "ix": "ix_%(table_name)s_%(column_0_N_name)s",
    "uq": "uq_%(table_name)s_%(column_0_N_name)s",
    "ck": "ck_%(table_name)s_%(constraint_name)s",
    "fk": "fk_%(table_name)s_%(column_0_N_name)s_%(referred_table_name)s",
    "pk": "pk_%(table_name)s",
}


class Base(DeclarativeBase):
    metadata = MetaData(naming_convention=NAMING_CONVENTION)


class FooEntity(Base):
    __tablename__ = "foo"
    __table_args__ = (
        CheckConstraint("status >= 0", name="status_non_negative"),
    )

    id: Mapped[int] = mapped_column(BIGINT, primary_key=True, nullable=False)
    name: Mapped[str] = mapped_column(VARCHAR(64), nullable=False)
    real_name: Mapped[str | None] = mapped_column(VARCHAR(96), nullable=True)
    is_enabled: Mapped[bool] = mapped_column(
        BOOLEAN,
        server_default=text("false"),
        nullable=False,
    )
    status: Mapped[int] = mapped_column(
        SMALLINT,
        server_default=text("1"),
        nullable=False,
    )
```

## 批量操作

- 批量插入、更新、删除使用 `insert()`、`update()`、`delete()` 构造面向实体类的 ORM DML 语句，通过 `session.execute()` 单次执行（当前 Session 无需同步已加载对象的内存状态时，可传 `execution_options={"synchronize_session": False}`）。

```python
from sqlalchemy import update

stmt = (
    update(FooEntity)
    .where(FooEntity.id.in_(ids))
    .values(status=0)
)
result = await session.execute(stmt)
```

## 会话生命周期

- 通过上下文管理器或依赖注入统一管理 `Session` 的创建、提交、回滚与关闭；异步场景下 `async_sessionmaker` 显式配置 `expire_on_commit=False`，避免提交后访问属性触发隐式 I/O。

```python
from collections.abc import AsyncIterator

from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker

session_factory = async_sessionmaker(engine, expire_on_commit=False)


async def get_session() -> AsyncIterator[AsyncSession]:
    async with session_factory() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
```
