# Python Day 105 Notes: NumPy

NumPy stores numbers in **arrays** and calculates on all of them at once, faster than Python loops.
```python
import numpy as np
a = np.array([[1, 2], [3, 4]])
print(a.shape, a * 10)       # (2, 2) and every value times 10
print(a.sum(axis=0))         # column totals [4 6]
print(a[a > 2])              # [3 4]
```
**Practice:** find the mean of each row.
