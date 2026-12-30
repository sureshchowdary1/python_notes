# Python Day 89 Notes: OAuth2 Authentication

OAuth2 lets an app get **limited access** without receiving your password from another service. For “Login with Google” use the authorization code flow with PKCE; OpenID Connect adds identity.
```python
from fastapi import Depends, FastAPI
from fastapi.security import OAuth2PasswordBearer
app = FastAPI()
oauth2 = OAuth2PasswordBearer(tokenUrl="token")

@app.get("/me")
def me(token: str = Depends(oauth2)):
    return {"received": bool(token)}
```
This only reads the bearer token; you must still verify it. The password flow is discouraged for new apps.
**Practice:** call `/me` without a token.
