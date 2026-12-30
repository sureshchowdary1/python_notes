# Python Day 61 Notes: Regular Expressions

A regex is a pattern for finding text. `\d` digit, `\w` letter, digit or `_`, `+` one or more, `{4}` exactly four, `()` group.
```python
import re
text = "Order A-1023 paid, order B-7 pending"
print(re.findall(r"[A-Z]-\d+", text))      # ['A-1023', 'B-7']
m = re.search(r"([A-Z])-(\d+)", text)
print(m.group(1), m.group(2))              # A 1023
print(bool(re.fullmatch(r"\d{6}", "534350")))  # True
print(re.sub(r"\s+", " ", "too    many"))  # too many
```
`search` looks anywhere; `fullmatch` must match the whole string, so use it for validation. `search` returns `None` when nothing matches.
**Practice:** validate a 10-digit phone number.
