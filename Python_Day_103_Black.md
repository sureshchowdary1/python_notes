# Python Day 103 Notes: Black Formatter

A **formatter** rewrites layout in one consistent style without changing behaviour.
```bash
pip install black
black .
black --check --diff .
```
Before: `x={ 'a':1 }`  After: `x = {"a": 1}`

`ruff format` is a similar alternative; use one of the two.
**Practice:** format an old project and read the diff.
