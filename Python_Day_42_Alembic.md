# Python Day 42 Notes: Alembic Migrations

## 1. Idea
A **migration** is a versioned change to the database structure.
## 2. Commands
```bash
pip install alembic
alembic init migrations
# alembic.ini: set sqlalchemy.url
# migrations/env.py: target_metadata = Base.metadata (import your Base)
alembic revision --autogenerate -m "create tables"
alembic upgrade head
alembic downgrade -1
alembic history
```
Read each generated file before applying it. A renamed column can appear as drop and add, which loses data.
## 3. Practice
- [ ] Add an `email` column, upgrade, then downgrade
