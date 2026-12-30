# Python Day 73 Notes: Metaclasses

A class is also an object, and its type is a **metaclass** (normally `type`). A metaclass controls how classes are created.
```python
class Registry(type):
    items = {}
    def __new__(mcls, name, bases, attrs):
        cls = super().__new__(mcls, name, bases, attrs)
        if bases:                      # skip the base class
            mcls.items[name] = cls
        return cls

class Plugin(metaclass=Registry): pass
class PDF(Plugin): pass
class CSV(Plugin): pass

print(list(Registry.items))  # ['PDF', 'CSV']
```
Most programs do not need one. Try `__init_subclass__` or a class decorator first.
**Practice:** rewrite this using `__init_subclass__`.
