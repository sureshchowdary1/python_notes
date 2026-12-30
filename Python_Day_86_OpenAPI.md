# Python Day 86 Notes: OpenAPI and Swagger

**OpenAPI** is a standard description of your API. **Swagger UI** is its test page. FastAPI serves `/docs` and `/openapi.json`.
```python
from fastapi import FastAPI
app = FastAPI(title="Shop API", version="1.0")

@app.get("/items/{item_id}", tags=["items"], summary="Get one item",
         responses={404: {"description": "Not found"}})
def get_item(item_id: int):
    return {"id": item_id}
```
The `responses` entry only documents; raise the 404 in your code.
**Practice:** open `/docs` and try the endpoint.
