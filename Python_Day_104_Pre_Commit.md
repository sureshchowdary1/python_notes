# Python Day 104 Notes: Pre-commit Hooks

Hooks run checks **before each commit**.
```yaml
# .pre-commit-config.yaml
repos:
  - repo: local
    hooks:
      - id: ruff
        name: ruff
        entry: ruff check
        language: system
        types: [python]
      - id: black
        name: black
        entry: black
        language: system
        types: [python]
```
```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files
```
Ruff and Black must be installed. Run the checks in CI too.
**Practice:** commit badly formatted code.
