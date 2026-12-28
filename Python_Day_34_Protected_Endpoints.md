# Python Day 34 Notes: Protected Endpoints and Secrets

## 1. Environment variables
Keep secrets out of code. Put them in the environment, or a `.env` file listed in `.gitignore`.
```bash
pip install "fastapi[standard]" pyjwt python-dotenv
python -c "import secrets; print(secrets.token_hex(32))"
```
`.env` file:
```text
SECRET_KEY=paste_the_generated_value
```

## 2. main.py
```python
import os
from datetime import datetime, timedelta, timezone
import jwt
from dotenv import load_dotenv
from fastapi import Depends, FastAPI, HTTPException
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm

load_dotenv()
SECRET = os.environ["SECRET_KEY"]
app = FastAPI()
oauth2 = OAuth2PasswordBearer(tokenUrl="login")

@app.post("/login")
def login(form: OAuth2PasswordRequestForm = Depends()):
    # Demo check only. Use the Day 32 hash check in real code.
    if (form.username, form.password) != ("demo", "demo-pass"):
        raise HTTPException(401, "Wrong username or password")
    exp = datetime.now(timezone.utc) + timedelta(minutes=30)
    token = jwt.encode({"sub": form.username, "exp": exp}, SECRET, algorithm="HS256")
    return {"access_token": token, "token_type": "bearer"}

def current_user(token: str = Depends(oauth2)):
    try:
        return jwt.decode(token, SECRET, algorithms=["HS256"])["sub"]
    except jwt.InvalidTokenError:
        raise HTTPException(401, "Invalid token")

@app.get("/me")
def me(user: str = Depends(current_user)):
    return {"user": user}
```
In /docs, press **Authorize**, log in, then call `/me`.

## 3. Practice
- [ ] Add an admin-only endpoint that returns 403 to others
