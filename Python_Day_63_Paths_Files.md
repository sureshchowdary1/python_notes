# Python Day 63 Notes: pathlib, os and shutil

`pathlib` works with paths as objects, `os` talks to the operating system, and `shutil` copies and moves whole files or folders.
```python
import os, shutil
from pathlib import Path

folder = Path("demo")
folder.mkdir(exist_ok=True)
f = folder / "a.txt"                 # / joins paths
f.write_text("hello", encoding="utf-8")
print(f.name, f.suffix, f.exists())  # a.txt .txt True
shutil.copy(f, folder / "b.txt")
print(sorted(p.name for p in folder.glob("*.txt")))  # ['a.txt', 'b.txt']
print(os.getcwd())                   # current folder
shutil.rmtree(folder)                # deletes everything inside!
```
**Common mistake:** running `rmtree` on an unchecked path. There is no undo.
**Practice:** sort files into folders by extension.
