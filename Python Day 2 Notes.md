# Python Day 2 Notes: Conditions, Loops, Functions

Type every example and change the values to see what happens.

## 1. Conditions

```python
marks = 72
if marks >= 90:
    print("A")
elif marks >= 60:
    print("B")
else:
    print("C")                      # output: B

result = "Pass" if marks >= 35 else "Fail"   # ternary
print(18 <= marks <= 100)           # chained comparison: True
```

**Truthiness:** `False`, `None`, `0`, `0.0`, `""`, `[]`, `()`, `{}`, `set()` and `range(0)` count as false. Ordinary other values count as true.

`and` and `or` return one of their operands and stop early: `"" or "Guest"` gives `"Guest"`.

### match (Python 3.10 and later)

```python
day = 6
match day:
    case 1:
        print("Monday")
    case 6 | 7:
        print("Weekend")
    case _:
        print("Weekday")
```

## 2. Loops

### for and range

```python
for i in range(5):          # 0 1 2 3 4
    print(i)
for i in range(2, 11, 2):   # 2 4 6 8 10
    print(i)
for i in range(5, 0, -1):   # 5 4 3 2 1
    print(i)
for ch in "abc":
    print(ch)
for i, fruit in enumerate(["apple", "mango"], start=1):
    print(i, fruit)
for name, age in zip(["A", "B"], [20, 30]):
    print(name, age)
```

### while

```python
count = 3
while count > 0:
    print(count)
    count -= 1      # without this the loop never ends
```

### break, continue, pass, else

| Keyword | What it does |
| --- | --- |
| `break` | Leaves the loop |
| `continue` | Skips to the next round |
| `pass` | Does nothing; a placeholder |
| loop `else` | Runs only if the loop ended without `break` |

```python
for n in range(2, 7):
    if n == 7:
        break
else:
    print("7 not found")

for row in range(1, 4):     # nested loop
    for col in range(row):
        print("*", end="")
    print()
```

## 3. Functions

```python
def greet(name, message="Hello"):
    """Return a greeting."""      # docstring
    return f"{message}, {name}"

print(greet("Suresh"))                  # positional
print(greet(message="Hi", name="Ravi")) # keyword
```

A function with no `return` gives back `None`. Returning `a, b` returns a tuple.

```python
def total(*args, **kwargs):
    print(args)     # tuple
    print(kwargs)   # dict
    return sum(args)

print(total(1, 2, 3, unit="kg"))

def kw_only(a, *, b):     # b must be passed by name
    return a + b

def pos_only(a, /, b):    # a must be passed by position
    return a + b
```

**Default value trap:** never use a list or dict as a default, because it is shared between calls.

```python
def add(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

### Scope

```python
count = 0
def increase():
    global count    # needed to reassign an outer variable
    count += 1
```

Python looks up names in this order: local, enclosing, global, built-in. Use `nonlocal` to reassign a variable of an enclosing function.

### lambda, type hints, recursion

```python
square = lambda x: x * x
print(sorted(["bbb", "a", "cc"], key=len))

def area(w: float, h: float) -> float:   # hints are not enforced
    return w * h

def fact(n):
    return 1 if n <= 1 else n * fact(n - 1)
```

## 4. Projects

```python
def calculate(a, op, b):
    if op == "+":
        return a + b
    if op == "-":
        return a - b
    if op == "*":
        return a * b
    if op == "/":
        return a / b if b != 0 else "Cannot divide by zero"
    return "Unknown operator"

while True:
    a = float(input("First number: "))
    op = input("Operator (+ - * /): ")
    b = float(input("Second number: "))
    print(calculate(a, op, b))
    if input("Again? (y/n): ") != "y":
        break
```

```python
import random
secret = random.randint(1, 100)
tries = 0
while True:
    guess = int(input("Guess 1 to 100: "))
    tries += 1
    if guess < secret:
        print("Too low")
    elif guess > secret:
        print("Too high")
    else:
        print(f"Correct in {tries} tries")
        break
```

Typing text instead of a number will crash these. You fix that with `try / except` in the error handling lesson.

## 5. Practice

- [ ] Print the multiplication table of a number
- [ ] Print FizzBuzz from 1 to 50
- [ ] Write a function that checks for a prime number
- [ ] Count the vowels in a sentence
- [ ] Limit the guessing game to 7 tries

## 6. Calling the functions from section 3

A **function** is a named block of code that runs only when you call it. Run these after the definitions above.

```python
print(kw_only(1, b=2))   # 3
print(pos_only(1, 2))    # 3
print(add("a"))          # ['a']
print(add("b"))          # ['b']
increase()
print(count)             # 1
print(square(4))         # 16
print(area(2, 3.5))      # 7.0
print(fact(5))           # 120
```
