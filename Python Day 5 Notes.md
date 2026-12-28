# Python Day 5 Notes: Sets and Dictionaries

## 1. Sets

A **set** is an unordered collection of unique items. It has no indexing.

```python
s = {3, 1, 2, 3}
print(s)            # {1, 2, 3}
empty = set()       # {} would create a dict
s.add(4)
s.update([5, 6])
s.remove(6)         # error if missing
s.discard(100)      # no error if missing
print(s, 2 in s)    # {1, 2, 3, 4, 5} True
```

## 2. Set operations

```python
a = {1, 2, 3}
b = {3, 4}
print(a | b)   # union: {1, 2, 3, 4}
print(a & b)   # intersection: {3}
print(a - b)   # difference: {1, 2}
print(a ^ b)   # symmetric difference: {1, 2, 4}
print({1} <= a, a >= {1})   # subset, superset: True True
```

## 3. Dictionaries

A **dictionary** stores key and value pairs. Keys are unique and must be hashable, such as strings, numbers or tuples of these.

```python
user = {"name": "Suresh", "age": 25}
print(user["name"])            # Suresh
print(user.get("city", "NA"))  # NA
user["city"] = "Hyderabad"     # add
user["age"] = 26               # update
del user["city"]
print(user)                    # {'name': 'Suresh', 'age': 26}
```

`user["missing"]` raises `KeyError`; `get` does not.

## 4. Dictionary methods

```python
d = {"a": 1, "b": 2}
print(list(d.keys()))     # ['a', 'b']
print(list(d.values()))   # [1, 2]
for key, value in d.items():
    print(key, value)
d.update({"c": 3})
d.setdefault("d", 4)
print(d.pop("a"))         # 1
print(d.popitem())        # ('d', 4)
print(d | {"z": 0})       # {'b': 2, 'c': 3, 'z': 0}
```

## 5. Nested data

```python
students = {"ravi": {"marks": [80, 90]}}
print(students["ravi"]["marks"][1])   # 90
```

This shape is what JSON from an API looks like.

## 6. Examples with calls

```python
def frequency(text):
    counts = {}
    for ch in text:
        counts[ch] = counts.get(ch, 0) + 1
    return counts

print(frequency("banana"))   # {'b': 1, 'a': 3, 'n': 2}

def common(a, b):
    return sorted(set(a) & set(b))

print(common([1, 2, 3], [2, 3, 4]))   # [2, 3]
```

## 7. Practice

- [ ] Remove duplicates from a list
- [ ] Find the most frequent word in a sentence
- [ ] Build a price list and total a shopping cart
