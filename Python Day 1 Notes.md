# Python Day 1 Notes

Type every example yourself and run it.

## 1. Syntax

- Python runs code line by line, with no semicolons needed.
- Indentation (4 spaces) marks a block, where Angular/TypeScript uses `{ }`.
- `#` starts a comment.
- Names are case-sensitive: `age` and `Age` are different.

```python
# This is a comment
age = 20
if age >= 18:
    print("Adult")
```

## 2. Input and output

```python
name = input("Your name: ")
print("Hello", name)
print(f"Hello, {name}!")   # f-string
```

`input()` always returns a string.

## 3. Variables

A variable is a name for a value. You don’t declare its type.

```python
x = 10
x = "ten"          # allowed: the type can change
a, b = 1, 2
a, b = b, a        # swap
PI = 3.14159       # capitals mean constant, by convention
```

Names use letters, digits and `_`, cannot start with a digit, and cannot be keywords such as `for` or `class`. Use `snake_case`.

## 4. Data types

| Type | Example | Meaning |
| --- | --- | --- |
| int | `25` | Whole number |
| float | `25.5` | Decimal number |
| str | `"Suresh"` | Text |
| bool | `True`, `False` | Yes or no |
| NoneType | `None` | No value |

```python
print(type(25))          # <class 'int'>
print(int("5") + 2)      # 7
print(float("2.5"))      # 2.5
print("Age: " + str(25)) # Age: 25
print(bool(""), bool("False"))  # False True
```

## 5. Operators

| Group | Operators | Example |
| --- | --- | --- |
| Arithmetic | `+ - * /` | `17 / 5` gives `3.4` |
| Floor division | `//` | `17 // 5` gives `3` |
| Remainder | `%` | `17 % 5` gives `2` |
| Power | `**` | `2 ** 3` gives `8` |
| Comparison | `== != > < >= <=` | `5 == 5` gives `True` |
| Logical | `and or not` | `True and False` gives `False` |
| Assignment | `= += -= *= /=` | `x += 1` |
| Membership | `in`, `not in` | `"a" in "cat"` gives `True` |
| Identity | `is`, `is not` | `x is None` |

Order: `**`, then `* / // %`, then `+ -`, then comparisons, then `not`, `and`, `or`. Use brackets when unsure.

## 6. What the projects need

Conditions and loops are Day 2 topics, so build the simple versions today and finish tomorrow.

| Project | Today | Day 2 adds |
| --- | --- | --- |
| Calculator | `input`, `float`, operators, `print` | `if` for choosing the operator, `while` to repeat |
| Guessing game | `random`, `input`, `int`, comparisons | `if` for hints, `while` until correct |

```python
# Calculator starter
a = float(input("First number: "))
b = float(input("Second number: "))
print(f"Sum: {a + b}")
print(f"Product: {a * b}")
```

```python
# Guessing game starter
import random
secret = random.randint(1, 10)
guess = int(input("Guess 1 to 10: "))
print(f"Correct? {guess == secret}")
```

## 7. Practice

- [ ] Print your name, age and city using one f-string
- [ ] Find the area of a rectangle from user input
- [ ] Convert Celsius to Fahrenheit: `c * 9 / 5 + 32`
- [ ] Check whether a number is even using `%`
- [ ] Split 500 seconds into minutes and seconds using `//` and `%`

## 8. More you should know

### Comments and line breaks

Python has no special multi-line comment syntax. Put `#` on each line. A triple-quoted string is used for docstrings, which document a module, function or class.

```python
# line one
# line two
"""This is a triple-quoted string.
It can span many lines."""
total = (1 + 2 +
         3)          # brackets let a line continue
```

### All built-in data types

| Type | Example | Can it change? |
| --- | --- | --- |
| int, float, complex, bool | `5`, `2.5`, `3+4j`, `True` | No |
| str | `"hi"` | No |
| list | `[1, 2]` | Yes |
| tuple | `(1, 2)` | No |
| range | `range(5)` | No |
| dict | `{"a": 1}` | Yes |
| set | `{1, 2}` | Yes |
| frozenset | `frozenset([1, 2])` | No |
| bytes | `b"hi"` | No |
| bytearray | `bytearray(b"hi")` | Yes |
| memoryview | `memoryview(b"hi")` | Depends on the source |
| NoneType | `None` | No |

### Extra operators and tools

```python
print(5 & 3, 5 | 3, 5 ^ 3, ~5)  # 1 7 6 -6
print(1 << 3, 16 >> 2)           # 8 4
if (n := len("Python")) > 3:     # walrus: assign and use
    print(n)                     # 6
a = [1]; b = [1]
print(a == b, a is b)            # True False
print("a", "b", sep="-", end="!\n")  # a-b!
print("Line1\nLine2\tTab")
print(round(3.14159, 2))         # 3.14
```
