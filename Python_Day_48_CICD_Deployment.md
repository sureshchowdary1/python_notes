# Python Day 48 Notes: CI/CD and Deployment

## 1. Ideas
**CI** tests every push. **CD** releases code that passed.
## 2. .github/workflows/ci.yml
```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.13"
      - run: pip install -r requirements.txt ruff pytest
      - run: ruff check .
      - run: pytest
```
## 3. Deploy checklist
HTTPS, secrets in the host’s settings, migrations before start, `/health` endpoint, logs, database backups.
## 4. Practice
- [ ] Break a test, push, and read the failed run
