# Python Day 15 Notes: Iterators and Generators

## 1. Definitions

An **iterable** can be looped over (list, str, dict). An **iterator** gives one item at a time with `next()`.

```python
it = iter([10, 20])
print(next(it))        # 10
print(next(it))        # 20
print(next(it, "end")) # end
```

Without a default, a finished iterator raises `StopIteration`.

## 2. Your own iterator

```python
class Countdown:
    def __init__(self, n):
        self.n = n
    def __iter__(self):
        return self
    def __next__(self):
        if self.n <= 0:
            raise StopIteration
        self.n -= 1
        return self.n + 1

print(list(Countdown(3)))   # [3, 2, 1]
```

## 3. Generators

A **generator** is a function with `yield`. It pauses and resumes, so it saves memory.

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

for x in countdown(3):
    print(x)               # 3 2 1

def chain():
    yield from [1, 2]
    yield from "ab"

print(list(chain()))       # [1, 2, 'a', 'b']

def naturals():
    n = 1
    while True:
        yield n
        n += 1

g = naturals()
print(next(g), next(g))    # 1 2
print(sum(x * x for x in range(4)))   # 14
```

A generator can be used only once.

## 4. Real example: read a large file

```python
def error_lines(path):
    with open(path, encoding="utf-8") as f:
        for line in f:
            if "ERROR" in line:
                yield line.strip()

with open("app.log", "w", encoding="utf-8") as f:
    f.write("OK\nERROR disk full\n")

for line in error_lines("app.log"):
    print(line)            # ERROR disk full
```

## 5. Practice

- [ ] Write a Fibonacci generator
- [ ] Write a generator for even numbers up to n
