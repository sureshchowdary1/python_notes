# Python Day 19 Notes: collections and itertools

## 1. collections

The **collections** module has special containers.

```python
from collections import Counter, defaultdict, deque, namedtuple

c = Counter("banana")
print(c.most_common(2))        # [('a', 3), ('n', 2)]

groups = defaultdict(list)     # creates missing keys
for w in ["apple", "ant", "bat"]:
    groups[w[0]].append(w)
print(dict(groups))            # {'a': ['apple', 'ant'], 'b': ['bat']}

q = deque([1, 2, 3])           # fast at both ends
q.appendleft(0)
q.append(4)
print(q.popleft(), q.pop())    # 0 4

Point = namedtuple("Point", ["x", "y"])
p = Point(1, 2)
print(p.x, p)                  # 1 Point(x=1, y=2)
```

## 2. itertools

The **itertools** module has fast tools for looping.

```python
from itertools import (chain, accumulate, product, permutations,
                       combinations, groupby, islice, count, cycle)

print(list(chain([1], [2, 3])))          # [1, 2, 3]
print(list(accumulate([1, 2, 3, 4])))    # [1, 3, 6, 10]
print(list(product("ab", [1, 2])))       # [('a', 1), ('a', 2), ('b', 1), ('b', 2)]
print(list(permutations("ab")))          # [('a', 'b'), ('b', 'a')]
print(list(combinations([1, 2, 3], 2)))  # [(1, 2), (1, 3), (2, 3)]
print(list(islice(count(10), 3)))        # [10, 11, 12]
print(list(islice(cycle("xy"), 4)))      # ['x', 'y', 'x', 'y']

words = sorted(["bat", "ant", "apple"])   # groupby needs sorted data
for key, group in groupby(words, key=lambda w: w[0]):
    print(key, list(group))
# a ['ant', 'apple']
# b ['bat']
```

## 3. Practice

- [ ] Find the three most common words in a file
- [ ] List all two-player teams from four names
