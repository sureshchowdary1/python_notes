# Python Day 12 Notes: Classes, Objects, Inheritance

## 1. Definitions

A **class** is a blueprint; an **object** is one instance of it. An **attribute** is its data and a **method** is its function. `self` means the current object.

## 2. Class and object

```python
class Student:
    school = "ABC"                 # class attribute, shared

    def __init__(self, name, marks):  # constructor
        self.name = name           # instance attributes
        self.marks = marks

    def result(self):
        return "Pass" if self.marks >= 35 else "Fail"

s = Student("Ravi", 70)
print(s.name, s.result(), s.school)   # Ravi Pass ABC
```

## 3. Instance, class and static methods

```python
class Pizza:
    count = 0

    def __init__(self, size):
        self.size = size
        Pizza.count += 1

    @classmethod
    def large(cls):
        return cls("large")

    @staticmethod
    def is_valid(size):
        return size in ("small", "large")

p = Pizza.large()
print(p.size, Pizza.count)     # large 1
print(Pizza.is_valid("huge"))  # False
```

## 4. Inheritance

**Inheritance** lets a child class reuse a parent class. `super()` calls the parent.

```python
class Person:
    def __init__(self, name):
        self.name = name

    def intro(self):
        return f"I am {self.name}"

class Teacher(Person):
    def __init__(self, name, subject):
        super().__init__(name)
        self.subject = subject

    def intro(self):                 # override
        return f"{super().intro()}, I teach {self.subject}"

t = Teacher("Sita", "Maths")
print(t.intro())                 # I am Sita, I teach Maths
print(isinstance(t, Person))     # True
print(issubclass(Teacher, Person))  # True
```

## 5. Multiple inheritance

```python
class A:
    def hi(self):
        return "A"

class B:
    def hi(self):
        return "B"

class C(A, B):
    pass

print(C().hi())   # A
print([k.__name__ for k in C.__mro__])  # ['C', 'A', 'B', 'object']
```

The **MRO** is the order Python searches for a method.

## 6. Practice

- [ ] Make a `BankAccount` with deposit and withdraw
- [ ] Make `SavingsAccount` inherit from it and add interest
