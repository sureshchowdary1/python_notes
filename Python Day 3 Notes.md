# Python Day 3 Notes: Strings and Mini Projects

Every function here is followed by its call and output.

## 1. What is a string?

A **string** is an ordered sequence of characters in quotes. It is **immutable**: you cannot change it, only make a new one.

```python
a = 'single'
b = "double"
c = """many
lines"""
print("He said \"hi\"")   # He said "hi"
print(r"C:\new\test")     # raw string: C:\new\test
```

## 2. Indexing and slicing

**Indexing** picks one character. **Slicing** picks a part with `[start:stop:step]`; `stop` is not included.

```python
s = "Python"
print(s[0], s[-1])   # P n
print(s[1:4])        # yth
print(s[:2], s[2:])  # Py thon
print(s[::-1])       # nohtyP
print(len(s))        # 6
```

## 3. Operations and methods

A **method** is a function that belongs to a value, called with a dot.

```python
print("ab" + "cd", "ha" * 3, "th" in s)  # abcd hahaha True
t = "  Hello World  ".strip()
print(t.upper())               # HELLO WORLD
print(t.lower())               # hello world
print(t.title())               # Hello World
print(t.replace("World", "Suresh"))  # Hello Suresh
print(t.split())               # ['Hello', 'World']
print("-".join(["a", "b"]))    # a-b
print(t.find("o"), t.count("o"))  # 4 2
print(t.startswith("He"), t.endswith("ld"))  # True True
print("123".isdigit(), "abc".isalpha(), "a1".isalnum())  # True True True
```

`find` returns -1 when the text is missing; `index` raises an error.

## 4. Formatting

```python
name, price = "Pen", 12.5
print(f"{name}: {price:.2f}")   # Pen: 12.50
print(f"[{name:<6}]")           # [Pen   ]
print(f"[{name:>6}]")           # [   Pen]
print(f"{1000000:,}")           # 1,000,000
print("{} costs {}".format(name, price))  # Pen costs 12.5
```

## 5. Mini projects

### Palindrome checker

A **palindrome** reads the same both ways.

```python
def is_palindrome(text):
    clean = "".join(ch for ch in text.lower() if ch.isalnum())
    return clean == clean[::-1]

print(is_palindrome("Madam"))   # True
print(is_palindrome("Python"))  # False
```

### Vowel and word counter

```python
def count_text(text):
    vowels = 0
    for ch in text.lower():
        if ch in "aeiou":
            vowels += 1
    return vowels, len(text.split())

print(count_text("I am learning Python"))  # (6, 4)
```

### Password checker

```python
def check_password(pw):
    if len(pw) < 8:
        return "Too short"
    has_digit = any(ch.isdigit() for ch in pw)
    has_upper = any(ch.isupper() for ch in pw)
    return "Strong" if has_digit and has_upper else "Weak"

print(check_password("abc"))         # Too short
print(check_password("abcdefgh"))    # Weak
print(check_password("Suresh2026"))  # Strong
```

### Caesar cipher

```python
def caesar(text, shift):
    result = ""
    for ch in text:
        if "a" <= ch <= "z":
            result += chr((ord(ch) - ord("a") + shift) % 26 + ord("a"))
        else:
            result += ch
    return result

print(caesar("abc", 3))    # def
print(caesar("def", -3))   # abc
```

## 6. Practice

- [ ] Reverse the order of words in a sentence
- [ ] Count how often each letter appears in a word
- [ ] Check whether two words are anagrams using `sorted`
- [ ] Capitalize each word without `title()`
