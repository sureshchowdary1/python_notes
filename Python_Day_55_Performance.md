# Python Day 55 Notes: Performance and the GIL

## 1. Rule
Measure first, then change the slowest part.
## 2. Code
```python
import cProfile, timeit, tracemalloc

print(timeit.timeit("999 in data", setup="data = list(range(1000))", number=10000))
print(timeit.timeit("999 in data", setup="data = set(range(1000))", number=10000))

def work(): return sum(i * i for i in range(100_000))

cProfile.run("work()", sort="cumulative")

tracemalloc.start()
data = [str(i) for i in range(10_000)]
print(tracemalloc.get_traced_memory())   # (current, peak) bytes
```
## 3. Free-threaded Python
Python 3.14 officially supports an optional build without the GIL (often `python3.14t`). The normal build still has the GIL. Locks are still needed for shared data.
## 4. Practice
- [ ] Profile your downloader
