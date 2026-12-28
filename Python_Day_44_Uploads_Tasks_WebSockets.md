# Python Day 44 Notes: Uploads, Background Tasks, WebSockets

## 1. Code
```python
from fastapi import BackgroundTasks, FastAPI, HTTPException, UploadFile, WebSocket, WebSocketDisconnect

app = FastAPI()

def record(name: str):
    print("processed", name)

@app.post("/upload")
async def upload(file: UploadFile, tasks: BackgroundTasks):
    data = await file.read(1_000_001)
    if len(data) > 1_000_000:
        raise HTTPException(413, "File too large")
    tasks.add_task(record, file.filename)   # runs after the response
    return {"size": len(data)}

@app.websocket("/ws")
async def echo(ws: WebSocket):
    await ws.accept()
    try:
        while True:
            await ws.send_text("Echo: " + await ws.receive_text())
    except WebSocketDisconnect:
        pass
```
Never use an uploaded filename as a path. Real apps must also authenticate WebSockets.
## 2. Practice
- [ ] Broadcast a message to all connected clients
