# Python Day 11 Notes: Expense Tracker Project

## 1. Goal

Build a menu program that adds, lists, totals and saves expenses. It uses functions, lists, dictionaries, JSON and error handling.

## 2. Complete code (expenses.py)

```python
import json
from datetime import date
from pathlib import Path

FILE = Path("expenses.json")

def load():
    try:
        return json.loads(FILE.read_text(encoding="utf-8"))
    except FileNotFoundError:
        return []

def save(items):
    FILE.write_text(json.dumps(items, indent=2), encoding="utf-8")

def add(items, amount, category):
    if amount <= 0:
        raise ValueError("Amount must be positive")
    items.append({"date": str(date.today()), "amount": amount, "category": category})
    save(items)

def total(items):
    return sum(i["amount"] for i in items)

def by_category(items):
    result = {}
    for i in items:
        result[i["category"]] = result.get(i["category"], 0) + i["amount"]
    return result

def main():
    items = load()
    while True:
        choice = input("1 Add, 2 List, 3 Total, 4 By category, 5 Exit: ")
        if choice == "1":
            try:
                add(items, float(input("Amount: ")), input("Category: ").strip().lower())
            except ValueError as e:
                print("Invalid:", e)
        elif choice == "2":
            for i in items:
                print(i["date"], i["category"], i["amount"])
        elif choice == "3":
            print(f"Total: {total(items):.2f}")
        elif choice == "4":
            print(by_category(items))
        elif choice == "5":
            break

if __name__ == "__main__":
    main()
```

## 3. How the calls flow

`main()` calls `load()` once. Choice 1 calls `add()`, which calls `save()`. Choices 3 and 4 call `total()` and `by_category()`.

## 4. Practice

- [ ] Add delete and edit options
- [ ] Filter by month
- [ ] Export to CSV
- [ ] Commit it with Git
