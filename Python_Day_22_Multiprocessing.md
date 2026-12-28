# Python Day 22 Notes: Multiprocessing

## 1. Definitions
A **process** is a separate running program with its own memory. Multiprocessing uses several CPU cores, so it suits **CPU-bound** work (heavy calculation). Always protect the start code with `if __name__ == "__main__":`.

## 2. Process
```python
from multiprocessing import Process

def greet(name):
    print("Hello", name)

if __name__ == "__main__":
    p = Process(target=greet, args=("Suresh",))
    p.start()
    p.join()   # Hello Suresh
```

## 3. Pool
```python
from concurrent.futures import ProcessPoolExecutor

def is_prime(n):
    return n > 1 and all(n % i for i in range(2, int(n ** 0.5) + 1))

if __name__ == "__main__":
    with ProcessPoolExecutor() as ex:
        print(list(ex.map(is_prime, [2, 9, 11])))   # [True, False, True]
```

## 4. Sharing results
Processes do not share normal variables. Use a queue.
```python
from multiprocessing import Process, Queue

def work(q, n):
    q.put(n * n)

if __name__ == "__main__":
    q = Queue()
    p = Process(target=work, args=(q, 5))
    p.start()
    print(q.get())   # 25
    p.join()
```

## 5. Threads or processes?
| Work | Use |
|---|---|
| Waiting on network or files | Threads or asyncio |
| Heavy calculation | Processes |

## 6. Practice
- [ ] Time a prime count with a normal loop and with a process pool
