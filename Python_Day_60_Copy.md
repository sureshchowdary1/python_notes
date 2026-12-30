# Python Day 60 Notes: Shallow Copy vs Deep Copy

Assignment copies nothing. A **shallow copy** makes a new outer object but shares the inner ones. A **deep copy** copies the inner ones too.
```python
import copy
a = [[1, 2], [3]]
s = copy.copy(a)             # same as a[:] for a list
d = copy.deepcopy(a)
a[0].append(9)
a.append([4])
print(s)                     # [[1, 2, 9], [3]]
print(d)                     # [[1, 2], [3]]
```
`s` sees the inner change but not the new outer item. Use deep copy for nested data you must change independently.
**Practice:** repeat with a dictionary of lists.
