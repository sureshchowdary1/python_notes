# Python Day 8 Notes: Exceptions and Error Handling

## 1. Errors and exceptions

A **syntax error** stops the program before it runs. An **exception** is an error raised while it runs.

| Exception | When it happens |
| --- | --- |
| `ValueError` | `int("abc")` |
| `TypeError` | `"a" + 1` |
| `ZeroDivisionError` | `1 / 0` |
| `IndexError` | `[1][5]` |
| `KeyError` | `{}["a"]` |
| `FileNotFoundError` | Opening a missing file |
| `AttributeError` | `None.upper()` |
| `NameError` | Using an undefined name |

## 2. try, except, else, finally

```python
def divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError:
        print("Cannot divide by zero")
    except TypeError as e:
        print("Wrong type:", e)
    else:                 # runs when there is no exception
        return result
    finally:              # always runs
        print("done")

print(divide(10, 2))   # done, then 5.0
print(divide(1, 0))    # Cannot divide by zero, done, None
divide(1, "a")         # Wrong type: ..., done
```

Several types can share one block: `except (ValueError, TypeError):`. Avoid a bare `except:`, because it also catches `Ctrl+C`.

## 3. raise and custom exceptions

```python
class InsufficientBalance(Exception):
    pass

def withdraw(balance, amount):
    if amount <= 0:
        raise ValueError("Amount must be positive")
    if amount > balance:
        raise InsufficientBalance("Not enough money")
    return balance - amount

for amount in (200, 900, -1):
    try:
        print(withdraw(500, amount))
    except (InsufficientBalance, ValueError) as e:
        print(e)
# 300
# Not enough money
# Amount must be positive
```

Use `raise` alone inside `except` to pass the same error upward. Use `raise NewError("...") from e` to keep the cause.

## 4. assert and logging errors

```python
import logging
assert 2 + 2 == 4, "math broke"   # for debugging, not input checks

try:
    int("x")
except ValueError:
    logging.exception("Conversion failed")   # logs the traceback
```

## 5. Example with calls

```python
def ask_int(prompt):
    while True:
        try:
            return int(input(prompt))
        except ValueError:
            print("Enter a whole number")

age = ask_int("Age: ")
print(age)
```

## 6. Practice

- [ ] Make the calculator survive wrong input
- [ ] Handle a missing file when loading contacts
- [ ] Create an `InvalidAge` exception and raise it
