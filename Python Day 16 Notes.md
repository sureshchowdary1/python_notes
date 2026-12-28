# Python Day 16 Notes: Decorators

## 1. Functions are objects

You can pass a function around and return it. A **closure** is an inner function that remembers outer variables.

```python
def multiplier(n):
    def inner(x):
        return x * n
    return inner

triple = multiplier(3)
print(triple(5))   # 15
```

## 2. What is a decorator?

A **decorator** is a function that wraps another function to add behavior. `@name` is shorthand for `func = name(func)`.

```python
from functools import wraps

def log_calls(func):
    @wraps(func)               # keeps the original name and docstring
    def wrapper(*args, **kwargs):
        print("Calling", func.__name__)
        result = func(*args, **kwargs)
        print("Result", result)
        return result
    return wrapper

@log_calls
def add(a, b):
    return a + b

add(2, 3)
# Calling add
# Result 5
```

## 3. Decorator with arguments

```python
def repeat(times):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(3)
def hello():
    print("hello")

hello()   # prints hello three times
```

## 4. Stacking and built-ins

With several decorators, the one nearest the function applies first.

```python
from functools import lru_cache

@lru_cache(maxsize=None)     # remembers results
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(50))   # 12586269025
```

Others you know: `@property`, `@classmethod`, `@staticmethod`, `@dataclass`. FastAPI routes such as `@app.get("/")` are decorators too.

## 5. Practice

- [ ] Write a timer decorator
- [ ] Write a retry decorator that tries three times
