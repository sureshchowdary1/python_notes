# Python Day 72 Notes: Descriptors and Properties

A **property** makes a method look like an attribute. A **descriptor** is a reusable version: an object with `__get__` or `__set__` placed on a class.
```python
class Positive:
    def __set_name__(self, owner, name):
        self.key = "_" + name
    def __get__(self, obj, owner=None):
        return self if obj is None else getattr(obj, self.key)
    def __set__(self, obj, value):
        if value <= 0:
            raise ValueError("must be positive")
        setattr(obj, self.key, value)

class Item:
    price = Positive()
    qty = Positive()
    def __init__(self, price, qty):
        self.price, self.qty = price, qty
    @property
    def total(self):
        return self.price * self.qty

print(Item(10, 3).total)     # 30
```
**Practice:** write a `NonEmpty` descriptor for names.
