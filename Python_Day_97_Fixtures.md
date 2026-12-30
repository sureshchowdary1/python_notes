# Python Day 97 Notes: pytest Fixtures

A **fixture** prepares what a test needs. Code after `yield` cleans up.
```python
import pytest

@pytest.fixture
def cart():
    items = []
    yield items
    items.clear()

def test_add(cart):
    cart.append("pen")
    assert cart == ["pen"]

def test_file(tmp_path):        # built-in fixture
    f = tmp_path / "a.txt"
    f.write_text("hi")
    assert f.read_text() == "hi"
```
Put shared fixtures in `conftest.py`.
**Practice:** make a database fixture.
