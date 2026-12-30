# Python Day 78 Notes: Weak References

A weak reference points to an object **without keeping it alive**. It is useful for caches.
```python
import gc, weakref

class Image: pass

img = Image()
ref = weakref.ref(img)
cache = weakref.WeakValueDictionary({"a": img})
print(ref() is img, len(cache))   # True 1
del img
gc.collect()
print(ref(), len(cache))          # None 0
```
Built-in `list`, `dict`, `int` and `str` objects cannot be weakly referenced directly.
**Practice:** use `weakref.finalize` to print when an object dies.
