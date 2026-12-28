# Python Day 4 Notes: Lists, Tuples, Slicing

## 1. Lists

A **list** is an ordered, changeable collection that allows duplicates.

```python
nums = [5, 2, 8]
empty = []
mixed = [1, "two", 3.0, True]
print(nums[0], nums[-1], len(nums))   # 5 8 3
nums[0] = 50
print(nums, 2 in nums)                # [50, 2, 8] True
```

## 2. List methods

```python
n = [5, 2, 8]
n.append(1)          # [5, 2, 8, 1]
n.insert(0, 9)       # [9, 5, 2, 8, 1]
n.extend([3, 3])     # [9, 5, 2, 8, 1, 3, 3]
n.remove(3)          # removes the first 3
last = n.pop()       # removes and returns 3
print(n)             # [9, 5, 2, 8, 1]
print(n.index(8), n.count(9))  # 3 1
n.sort()             # [1, 2, 5, 8, 9]
n.reverse()          # [9, 8, 5, 2, 1]
del n[0]             # [8, 5, 2, 1]
print(sum(n), min(n), max(n))  # 16 1 8
n.clear()            # []
```

`sort()` changes the list; `sorted()` returns a new one.

## 3. Slicing

**Slicing** takes a part using `[start:stop:step]`.

```python
a = [0, 1, 2, 3, 4, 5]
print(a[1:4])    # [1, 2, 3]
print(a[:3])     # [0, 1, 2]
print(a[-2:])    # [4, 5]
print(a[::2])    # [0, 2, 4]
print(a[::-1])   # [5, 4, 3, 2, 1, 0]
a[1:3] = [10, 20]
print(a)         # [0, 10, 20, 3, 4, 5]
```

## 4. Copying and nested lists

```python
import copy
x = [[1, 2], [3, 4]]
alias = x                 # same list
shallow = x.copy()        # new outer list, same inner lists
deep = copy.deepcopy(x)   # fully separate
x[0][0] = 99
print(alias[0][0], shallow[0][0], deep[0][0])  # 99 99 1
```

## 5. Tuples

A **tuple** is an ordered collection that cannot be changed.

```python
point = (3, 4)
single = (5,)          # the comma makes it a tuple
x, y = point           # unpacking
first, *rest = (1, 2, 3)
print(x, y, rest)      # 3 4 [2, 3]
print(point.count(3), point.index(4))  # 1 1
```

## 6. Example with calls

```python
def stats(marks):
    return min(marks), max(marks), sum(marks) / len(marks)

low, high, avg = stats([60, 80, 70])
print(low, high, avg)   # 60 80 70.0

def unique(items):
    result = []
    for item in items:
        if item not in result:
            result.append(item)
    return result

print(unique([1, 2, 1, 3, 2]))  # [1, 2, 3]
```

## 7. Practice

- [ ] Find the second largest number in a list
- [ ] Merge two lists and sort them
- [ ] Rotate a list by two places using slicing
