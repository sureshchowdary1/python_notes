# Python Day 64 Notes: Environment Variables and python-dotenv

Environment variables keep settings and secrets **outside the code**. A `.env` file holds them on your machine.
```bash
pip install python-dotenv
```
```text
# .env  (add this file to .gitignore)
API_KEY=abc123
DEBUG=false
```
```python
import os
from dotenv import load_dotenv

load_dotenv()                        # existing variables are kept
key = os.getenv("API_KEY")
if not key:
    raise RuntimeError("API_KEY is missing")
debug = os.getenv("DEBUG", "false").lower() == "true"
print(debug)                         # False
```
Values are always text, so `bool("false")` would wrongly give `True`.
**Practice:** read a `PORT` number with a default.
