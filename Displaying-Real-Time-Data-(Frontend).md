## Websocket/Fast API for Real-Time Updates

* updates every 30 seconds, python and in-line js pseudo w/fastapi
```
from fastapi import FastAPI, WebSocket
from datetime import datetime
import asyncio

app = FastAPI()
connected_clients = []

async def send_peak_hours():
    """Broadcast updated peak hours to all connected clients."""
    while True: # iter forever
        peak_hours = get_dynamic_peak_hours()
        for client in connected_clients: # grab the peak hours
            await client.send_json({"peak_hours": peak_hours})
        await asyncio.sleep(30)  # sleep for 30 or however long

# @app.websocket("/ws/peak-hours")
async def peak_hours_ws(websocket: WebSocket):
    await websocket.accept()
    connected_clients.append(websocket)
    try:
        while True:
            await websocket.receive_text()  # await the response
    except Exception:
        connected_clients.remove(websocket)
```