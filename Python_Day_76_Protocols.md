# Python Day 76 Notes: Protocols

A `Protocol` is duck typing with type checking. A class matches if it has the right methods; **no inheritance is needed**.
```python
from typing import Protocol

class Sender(Protocol):
    def send(self, text: str) -> str: ...

class Email:
    def send(self, text: str) -> str:
        return "email: " + text

def notify(s: Sender) -> str:
    return s.send("hi")

print(notify(Email()))       # email: hi
```
Tools such as mypy check this; Python does not enforce it while running. Use an ABC when you want to share code or block incomplete classes.
**Practice:** add an `SMS` sender and run mypy.
