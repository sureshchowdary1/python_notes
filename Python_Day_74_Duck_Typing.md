# Python Day 74 Notes: Duck Typing

Python cares about **what an object can do**, not its class. If it has the method you call, it works.
```python
class Dog:
    def speak(self): return "Woof"
class Robot:
    def speak(self): return "Beep"

for thing in (Dog(), Robot()):
    print(thing.speak())     # Woof, then Beep
```
The style **EAFP** means try first and handle the error.
```python
try:
    size = len(5)
except TypeError:
    size = 0
print(size)                  # 0
```
**Practice:** write a function that accepts any iterable.
