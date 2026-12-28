# Python Day 17 Notes: Context Managers

## 1. What is a context manager?

A **context manager** sets something up and always cleans it up. You use it with `with`. It works for files, locks and database connections.

```python
with open("a.txt", "w") as f:
    f.write("hi")
print(f.closed)   # True
```

## 2. Class based

`__enter__` runs at the start and `__exit__` runs at the end, even after an error.

```python
import time

class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self

    def __exit__(self, exc_type, exc, tb):
        self.elapsed = time.perf_counter() - self.start
        print(f"Took {self.elapsed:.3f}s")
        return False          # True would hide the exception

with Timer():
    sum(range(1_000_000))     # prints the time taken
```

## 3. With contextlib

```python
from contextlib import contextmanager, suppress

@contextmanager
def tag(name):
    print(f"<{name}>")
    try:
        yield
    finally:
        print(f"</{name}>")

with tag("p"):
    print("text")
# <p>
# text
# </p>

with suppress(FileNotFoundError):
    open("missing.txt")      # error is ignored
```

## 4. Database example

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:")) as con:
    with con:                 # commits or rolls back; does not close
        con.execute("CREATE TABLE t(x)")
        con.execute("INSERT INTO t VALUES (1)")
    print(con.execute("SELECT x FROM t").fetchall())   # [(1,)]
```

## 5. Practice

- [ ] Write a context manager that changes folder and returns back
- [ ] Rewrite `Timer` with `@contextmanager`
