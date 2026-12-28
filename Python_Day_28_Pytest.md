# Python Day 28 Notes: Testing with pytest

## 1. Definitions
A **test** checks that code gives the expected result. **pytest** finds files named `test_*.py` and functions named `test_*`.

## 2. Code and tests
```python
# calc.py
def divide(a, b):
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b
```
```python
# test_calc.py
import pytest
from calc import divide

def test_divide():
    assert divide(10, 2) == 5

def test_zero():
    with pytest.raises(ValueError):
        divide(1, 0)

@pytest.mark.parametrize("a,b,expected", [(9, 3, 3), (1, 4, 0.25)])
def test_many(a, b, expected):
    assert divide(a, b) == expected

@pytest.fixture
def numbers():
    return [1, 2, 3]

def test_sum(numbers):
    assert sum(numbers) == 6

def test_file(tmp_path):
    p = tmp_path / "a.txt"
    p.write_text("hi")
    assert p.read_text() == "hi"
```
```bash
pip install pytest
pytest -v
```
pytest calls the test functions for you. A **fixture** supplies setup data.

## 3. Practice
- [ ] Test the expense tracker's `total` and `add`
