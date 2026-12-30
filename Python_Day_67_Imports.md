# Python Day 67 Notes: Absolute and Relative Imports

An **absolute** import starts from the top package. A **relative** import starts from the current file: `.` is this package, `..` is its parent.
```text
project/
  shop/
    __init__.py
    prices.py
    cart.py
```
```python
# shop/prices.py
TAX = 0.18
```
```python
# shop/cart.py
from shop.prices import TAX      # absolute
from .prices import TAX          # relative (use one of the two)
print(TAX)
```
Run from `project/` with `python -m shop.cart`. Running `python shop/cart.py` breaks relative imports. Never name your file like a library, such as `random.py`.
**Practice:** create a subpackage and import with `..`.
