# Python Day 70 Notes: Method Resolution Order

MRO is the **order in which Python searches classes** for a method. A child comes before its parents, and parents keep the order you wrote.
```python
class A:
    def hi(self): return "A"
class B(A): pass
class C(A):
    def hi(self): return "C"
class D(B, C): pass

print(D().hi())                          # C
print([k.__name__ for k in D.__mro__])   # ['D', 'B', 'C', 'A', 'object']
```
`C` wins over `A` because a subclass is searched before its parent.
**Practice:** change to `D(C, B)` and print the MRO.
