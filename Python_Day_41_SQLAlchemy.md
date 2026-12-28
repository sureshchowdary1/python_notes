# Python Day 41 Notes: SQLAlchemy

## 1. Idea
An **ORM** maps classes to tables. The **N+1 problem** is one query for the list, then one more per row.
```bash
pip install sqlalchemy "psycopg[binary]"
```
## 2. Models and queries
```python
from sqlalchemy import ForeignKey, create_engine, select
from sqlalchemy.orm import (DeclarativeBase, Mapped, Session,
                            mapped_column, relationship, selectinload)

class Base(DeclarativeBase): pass

class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str]
    orders: Mapped[list["Order"]] = relationship()

class Order(Base):
    __tablename__ = "orders"
    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
    total: Mapped[float]

engine = create_engine("sqlite:///:memory:")
Base.metadata.create_all(engine)
with Session(engine) as s:
    s.add(User(name="Ravi", orders=[Order(total=250)]))
    s.commit()
    for u in s.scalars(select(User).options(selectinload(User.orders))):
        print(u.name, len(u.orders))   # Ravi 1
```
## 3. Practice
- [ ] Use `echo=True` and count queries without `selectinload`
