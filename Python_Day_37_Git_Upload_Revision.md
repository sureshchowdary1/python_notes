# Python Day 37 Notes: Git Upload and Revision

## 1. Prepare
Create `.gitignore`:
```text
.venv/
.env
*.db
__pycache__/
.pytest_cache/
```
Then:
```bash
pip freeze > requirements.txt
```
Add a `README.md` saying what the project does, how to install, run and test it, and the endpoint list.

## 2. Upload
Create an empty repository on GitHub, then:
```bash
git init
git add .
git status          # check that no secrets are listed
git commit -m "Expense API with login"
git branch -M main
git remote add origin https://github.com/<user>/expense-api.git
git push -u origin main
```

## 3. Revision
- [ ] Explain list, tuple, set and dict differences
- [ ] Write a decorator and a generator from memory
- [ ] Explain threads, processes and asyncio
- [ ] Explain hashing and JWT
- [ ] Rebuild one endpoint without looking

## 4. Explaining your project in an interview
Say what it does, how login works, one problem you solved and what you would improve next.
