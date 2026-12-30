# Python Day 115 Notes: SQL Integration using SQLAlchemy

An **engine** manages connections and works with pandas.
```python
import pandas as pd
from sqlalchemy import create_engine, text

engine = create_engine("sqlite:///shop.db")
pd.DataFrame({"name": ["pen"], "price": [10]}).to_sql(
    "goods", engine, if_exists="replace", index=False)
with engine.connect() as con:
    q = text("SELECT * FROM goods WHERE price > :p")
    print(pd.read_sql(q, con, params={"p": 5}))
```
Use parameters, never string formatting, to prevent SQL injection.
**Practice:** switch the URL to PostgreSQL.
