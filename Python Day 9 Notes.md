# Python Day 9 Notes: Modules, Packages, pip, Virtual Environments

## 1. Modules

A **module** is a `.py` file whose code you can import.

```python
# mathutils.py
PI = 3.14159

def circle_area(r):
    return PI * r * r

if __name__ == "__main__":   # runs only when this file is run directly
    print(circle_area(1))    # 3.14159
```

```python
# main.py (same folder)
import mathutils
from mathutils import circle_area as area

print(mathutils.circle_area(2))   # 12.56636
print(area(3))                    # 28.27431
```

Avoid `from x import *`, and never name your file after a standard module such as `random.py`.

## 2. Standard library

```python
import math, random, os, sys, datetime
print(math.sqrt(16), math.ceil(2.1), math.floor(2.9))  # 4.0 3 2
print(random.choice([1, 2, 3]))
print(os.getcwd())
print(sys.version)
print(datetime.date.today())
```

## 3. Packages

A **package** is a folder of modules, usually with `__init__.py`.

```text
shop/
    __init__.py
    billing.py      # def total(items): return sum(items)
main.py
```

```python
# main.py
from shop.billing import total
print(total([10, 20]))   # 30
```

## 4. Virtual environments and pip

A **virtual environment** keeps each project’s libraries separate. **pip** installs libraries.

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
source .venv/bin/activate     # Mac or Linux
pip install requests
pip list
pip freeze > requirements.txt
pip install -r requirements.txt
deactivate
```

This is like `node_modules` and `package.json` in Angular.

## 5. Practice

- [ ] Move your calculator functions into a module and call them
- [ ] Create a venv and install `requests`
