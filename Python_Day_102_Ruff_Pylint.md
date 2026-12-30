# Python Day 102 Notes: Ruff and Pylint

A **linter** finds mistakes without running code. Ruff is very fast; Pylint does deeper checks.
```bash
pip install ruff pylint
ruff check .
ruff check . --fix
pylint app/
```
```toml
# pyproject.toml
[tool.ruff.lint]
select = ["E", "F", "I", "B"]
```
**Practice:** add an unused import and run both.
