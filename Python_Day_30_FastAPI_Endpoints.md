# Python Day 30 Notes: FastAPI Endpoints

## 1. Definitions
**FastAPI** is a framework for building APIs. An **endpoint** is a URL plus a method. A **Pydantic model** validates request data.

## 2. Setup
```bash
pip install "fastapi[standard]"
fastapi dev main.py
```
Open http://127.0.0.1:8000/docs to try the endpoints.

## 3. main.py
```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

app = FastAPI()
items = {}

class Item(BaseModel):
    name: str = Field(min_length=1)
    price: float = Field(gt=0)

@app.post("/items", status_code=201)
def create_item(item: Item):
    item_id = max(items, default=0) + 1
    items[item_id] = item
    return {"id": item_id, **item.model_dump()}

@app.get("/items")
def list_items(limit: int = 10):          # query parameter
    return list(items.values())[:limit]

@app.get("/items/{item_id}")
def get_item(item_id: int):               # path parameter
    if item_id not in items:
        raise HTTPException(404, "Item not found")
    return items[item_id]

@app.delete("/items/{item_id}", status_code=204)
def delete_item(item_id: int):
    if items.pop(item_id, None) is None:
        raise HTTPException(404, "Item not found")
```
FastAPI calls these functions when a matching request arrives.

## 4. Call it
```bash
curl -X POST http://127.0.0.1:8000/items -H "Content-Type: application/json" -d '{"name":"Pen","price":10}'
curl http://127.0.0.1:8000/items/1
```
In Windows PowerShell, use the /docs page instead.

## 5. Practice
- [ ] Add a PUT endpoint
