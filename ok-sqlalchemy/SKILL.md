---
name: ok-sqlalchemy
description: 在编写、修改、重构或审查 SQLAlchemy 模型与数据库访问代码时使用，遵循统一的 2.0 声明式建模、约束命名及字段定义约定。
---

## 模型与约束命名

- 实体类名以 `Entity` 结尾（如 `FooEntity`）；多对多等关联表同样定义为实体类。
- 每个实体类显式声明 `__tablename__`，不在基类或 Mixin 中通过 `declared_attr` 自动推导表名。
- 在 `DeclarativeBase` 的 `MetaData` 中显式配置 `naming_convention` 统一索引与约束命名；`CheckConstraint` 的 `name` 仅传入业务短名称（如 `status_non_negative`）。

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
