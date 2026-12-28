# Python Day 6 Notes: Comprehensions, Scope, Lambda, Recursion, Project

## 1. Comprehensions

A **comprehension** builds a collection in one line.

```python
squares = [x * x for x in range(5)]            # [0, 1, 4, 9, 16]
evens = [x for x in range(10) if x % 2 == 0]   # [0, 2, 4, 6, 8]
labels = ["even" if x % 2 == 0 else "odd" for x in range(3)]  # ['even', 'odd', 'even']
pairs = [(i, j) for i in range(2) for j in range(2)]  # [(0, 0), (0, 1), (1, 0), (1, 1)]
sq_map = {x: x * x for x in range(3)}          # {0: 0, 1: 1, 2: 4}
mods = {x % 3 for x in range(10)}              # {0, 1, 2}
gen = (x for x in range(3))                    # generator, not a tuple
print(sum(gen))                                # 3
```

## 2. Scope

**Scope** is where a name can be used. Order: local, enclosing, global, built-in.

```python
x = "global"
def outer():
    x = "enclosing"
    def inner():
        nonlocal x
        x = "changed"
    inner()
    return x

print(outer())  # changed
print(x)        # global
```

## 3. Lambda, map, filter, sorted

A **lambda** is a small unnamed function with one expression.

```python
double = lambda n: n * 2
print(double(4))                                  # 8
print(list(map(double, [1, 2, 3])))               # [2, 4, 6]
print(list(filter(lambda n: n > 1, [1, 2, 3])))   # [2, 3]
people = [("A", 30), ("B", 20)]
print(sorted(people, key=lambda p: p[1]))         # [('B', 20), ('A', 30)]
```

## 4. Recursion

**Recursion** is a function calling itself. It needs a base case that stops it.

```python
def factorial(n):
    if n <= 1:          # base case
        return 1
    return n * factorial(n - 1)

def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

def flatten(items):
    result = []
    for i in items:
        if isinstance(i, list):
            result.extend(flatten(i))
        else:
            result.append(i)
    return result

print(factorial(5))               # 120
print(fib(7))                     # 13
print(flatten([1, [2, [3, 4]]]))  # [1, 2, 3, 4]
```

Python stops very deep recursion with `RecursionError` (the usual limit is about 1000 calls).

## 5. Project: contact book

```python
contacts = {}

def add_contact(name, phone):
    contacts[name] = phone

def search(name):
    return contacts.get(name, "Not found")

def delete(name):
    return contacts.pop(name, None) is not None

def show_all():
    for name, phone in sorted(contacts.items()):
        print(name, phone)

while True:
    choice = input("1 Add, 2 Search, 3 Delete, 4 Show, 5 Exit: ")
    if choice == "1":
        add_contact(input("Name: "), input("Phone: "))
    elif choice == "2":
        print(search(input("Name: ")))
    elif choice == "3":
        print(delete(input("Name: ")))
    elif choice == "4":
        show_all()
    elif choice == "5":
        break
```

## 6. Practice

- [ ] Make a list of squares of odd numbers up to 20
- [ ] Add an update option to the contact book
- [ ] Write a recursive sum of a list
