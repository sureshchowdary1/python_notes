# Python Day 80 Notes: Performance Profiling

Profiling shows **where time goes**, so you fix the right part. `timeit` compares small snippets; `cProfile` checks a whole program.
```python
import cProfile, pstats, timeit

def slow(n):
    text = []
    for i in range(n):
        text = text + [i]        # copies the list every time
    return text

def fast(n):
    return list(range(n))

print(timeit.timeit(lambda: slow(2000), number=20))
print(timeit.timeit(lambda: fast(2000), number=20))  # much smaller

with cProfile.Profile() as pr:
    slow(5000)
pstats.Stats(pr).sort_stats("cumulative").print_stats(5)
```
In the report, `tottime` is time inside the function; `cumtime` includes the functions it calls.
**Practice:** profile one of your projects.
