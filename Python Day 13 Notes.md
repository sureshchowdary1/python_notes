# Python Day 13 Notes: Polymorphism, Encapsulation, Dunder Methods, Dataclasses

## 1. Polymorphism

**Polymorphism** means one call works on different types.

```python
class Dog:
    def sound(self):
        return "Woof"

class Cat:
    def sound(self):
        return "Meow"

for pet in (Dog(), Cat()):
    print(pet.sound())     # Woof, then Meow
```

This is **duck typing**: only the method matters, not the class.

## 2. Encapsulation and property

**Encapsulation** protects data behind methods. `_name` means internal by convention; `__name` is renamed to avoid clashes. Neither is truly private.

```python
class Account:
    def __init__(self, balance):
        self._balance = balance

    @property
    def balance(self):
        return self._balance

    @balance.setter
    def balance(self, value):
        if value < 0:
            raise ValueError("Negative balance")
        self._balance = value

a = Account(100)
a.balance = 200
print(a.balance)   # 200
```

## 3. Abstract classes

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self): ...

class Square(Shape):
    def __init__(self, side):
        self.side = side
    def area(self):
        return self.side ** 2

print(Square(4).area())   # 16
```

## 4. Dunder methods

**Dunder** (double underscore) methods let your objects work with built-in syntax.

```python
class Cart:
    def __init__(self, items):
        self.items = items
    def __str__(self):
        return f"Cart with {len(self.items)} items"
    def __repr__(self):
        return f"Cart({self.items!r})"
    def __len__(self):
        return len(self.items)
    def __getitem__(self, i):
        return self.items[i]
    def __eq__(self, other):
        return isinstance(other, Cart) and self.items == other.items
    def __add__(self, other):
        return Cart(self.items + other.items)

c = Cart(["pen"]) + Cart(["book"])
print(c)          # Cart with 2 items
print(repr(c))    # Cart(['pen', 'book'])
print(len(c), c[0], c == Cart(["pen", "book"]))  # 2 pen True
```

## 5. Dataclasses

A **dataclass** writes `__init__`, `__repr__` and `__eq__` for you.

```python
from dataclasses import dataclass, field

@dataclass
class Product:
    name: str
    price: float = 0.0
    tags: list = field(default_factory=list)

print(Product("Pen", 10))   # Product(name='Pen', price=10, tags=[])
```

Use `@dataclass(frozen=True)` to make objects read-only.

## 6. Practice

- [ ] Add `__lt__` to Product and sort a list
- [ ] Make a Circle shape
