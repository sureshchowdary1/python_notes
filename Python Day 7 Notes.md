# Python Day 7 Notes: File Handling, CSV, JSON

## 1. Files

A **file** stores data after the program ends. `with` closes it automatically, even after an error.

| Mode | Meaning |
| --- | --- |
| `r` | Read (default); file must exist |
| `w` | Write; erases old content |
| `a` | Append to the end |
| `x` | Create; fails if it exists |
| `b`, `+` | Binary; read and write |

```python
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("line one\n")
    f.writelines(["line two\n", "line three\n"])

with open("notes.txt", encoding="utf-8") as f:
    print(f.readline().strip())   # line one
    print(f.readlines())          # ['line two\n', 'line three\n']

with open("notes.txt", encoding="utf-8") as f:
    for line in f:                # memory friendly
        print(line.strip())
```

## 2. Paths

```python
from pathlib import Path
p = Path("data") / "a.txt"
p.parent.mkdir(exist_ok=True)
p.write_text("hello", encoding="utf-8")
print(p.exists(), p.name, p.suffix)   # True a.txt .txt
print(p.read_text(encoding="utf-8"))  # hello
```

## 3. CSV

**CSV** is a text table with comma-separated values. Values are read back as strings.

```python
import csv
rows = [{"name": "Ravi", "marks": 80}, {"name": "Sita", "marks": 90}]

with open("m.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.DictWriter(f, fieldnames=["name", "marks"])
    w.writeheader()
    w.writerows(rows)

with open("m.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        print(row["name"], int(row["marks"]))
```

## 4. JSON

**JSON** is the text format APIs use to exchange data.

```python
import json
data = {"name": "Suresh", "active": True, "car": None}
text = json.dumps(data)
print(text)   # {"name": "Suresh", "active": true, "car": null}
print(json.loads(text)["name"])   # Suresh

with open("u.json", "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2)
with open("u.json", encoding="utf-8") as f:
    print(json.load(f))
```

`dumps`/`loads` work with strings; `dump`/`load` work with files.

## 5. Example with calls

```python
import json
from pathlib import Path
FILE = Path("todo.json")

def load_tasks():
    return json.loads(FILE.read_text()) if FILE.exists() else []

def add_task(task):
    tasks = load_tasks()
    tasks.append(task)
    FILE.write_text(json.dumps(tasks))

add_task("Learn files")
print(load_tasks())   # ['Learn files'] on the first run
```

## 6. Practice

- [ ] Count lines and words in a text file
- [ ] Save the contact book to JSON
- [ ] Read a CSV and print the top scorer
