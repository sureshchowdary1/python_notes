# Python Day 96 Notes: unittest Framework

`unittest` is built in. Tests are methods starting with `test_`.
```python
import unittest

class TestList(unittest.TestCase):
    def setUp(self):
        self.items = [1, 2]
    def test_sum(self):
        self.assertEqual(sum(self.items), 3)
    def test_error(self):
        with self.assertRaises(IndexError):
            self.items[5]

if __name__ == "__main__":
    unittest.main()
```
**Practice:** test a calculator.
