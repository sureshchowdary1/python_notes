# Python Day 66 Notes: Custom Exception Classes

Your own exceptions name the problem and let callers catch exactly that. Inherit from `Exception`, with one base class per project.
```python
class BankError(Exception):
    pass

class LowBalance(BankError):
    def __init__(self, balance, amount):
        super().__init__(f"Balance {balance}, needed {amount}")
        self.short_by = amount - balance

def withdraw(balance, amount):
    if amount > balance:
        raise LowBalance(balance, amount)
    return balance - amount

try:
    withdraw(100, 150)
except LowBalance as e:
    print(e, "| short by", e.short_by)  # Balance 100, needed 150 | short by 50
```
Use `raise NewError() from e` to keep the original cause.
**Practice:** add `InvalidAmount` for negative values.
