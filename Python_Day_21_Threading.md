# Python Day 21 Notes: Threading

## 1. Definitions
A **thread** is a path of execution inside a program. Threads help **I/O-bound** work (downloads, file and network waits). In standard CPython the **GIL** lets one thread run Python code at a time, so threads rarely speed up heavy calculation.

## 2. Basic threads
```python
import threading
import time

def work(name, sec):
    time.sleep(sec)
    print(name, "done")

t1 = threading.Thread(target=work, args=("A", 1))
t2 = threading.Thread(target=work, args=("B", 0.5))
t1.start()
t2.start()
t1.join()   # wait for both
t2.join()
# B done, then A done; about 1s in total
```

## 3. ThreadPoolExecutor
```python
from concurrent.futures import ThreadPoolExecutor, as_completed

def square(n):
    return n * n

with ThreadPoolExecutor(max_workers=3) as ex:
    print(list(ex.map(square, [1, 2, 3])))   # [1, 4, 9]
    futures = [ex.submit(square, n) for n in (4, 5)]
    for f in as_completed(futures):
        print(f.result())                    # 16 and 25, in finishing order
```

## 4. Race condition and lock
A **race condition** happens when threads change shared data together. A **lock** allows one at a time.
```python
import threading

count = 0
lock = threading.Lock()

def add():
    global count
    for _ in range(10000):
        with lock:
            count += 1

threads = [threading.Thread(target=add) for _ in range(4)]
for t in threads:
    t.start()
for t in threads:
    t.join()
print(count)   # 40000
```

## 5. Queue
```python
import queue
import threading

q = queue.Queue()

def worker():
    while True:
        item = q.get()
        print("got", item)
        q.task_done()

threading.Thread(target=worker, daemon=True).start()
for i in range(3):
    q.put(i)
q.join()   # got 0, got 1, got 2
```

## 6. Practice
- [ ] Run five sleeping tasks with and without threads and compare the time
