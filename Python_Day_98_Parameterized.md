# Python Day 98 Notes: Parameterized Testing

One test runs with many inputs.
```python
import pytest

@pytest.mark.parametrize("n, expected", [(2, True), (3, False), (0, True)])
def test_even(n, expected):
    assert (n % 2 == 0) is expected
```
Run `pytest -v` to see three results. Include edge cases.
**Practice:** test a palindrome function.
