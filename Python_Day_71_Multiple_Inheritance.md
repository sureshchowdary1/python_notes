# Python Day 71 Notes: Multiple Inheritance in Depth

`super()` calls the **next class in the MRO**, which is not always the direct parent. Each class should accept `**kwargs` and pass them on.
```python
class Base:
    def __init__(self, **kw):
        super().__init__(**kw)

class Named(Base):
    def __init__(self, name, **kw):
        self.name = name
        super().__init__(**kw)

class Aged(Base):
    def __init__(self, age, **kw):
        self.age = age
        super().__init__(**kw)

class Person(Named, Aged): pass

p = Person(name="Ravi", age=20)
print(p.name, p.age)         # Ravi 20
```
**Common mistake:** calling `Named.__init__` directly, which can skip classes. Prefer composition when the classes are unrelated.
**Practice:** add a `City` class.
