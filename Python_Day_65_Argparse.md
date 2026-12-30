# Python Day 65 Notes: Command-line Arguments (argparse)

`argparse` reads what you type after the script name, checks types and builds `--help`.
```python
import argparse

p = argparse.ArgumentParser(description="Greet someone")
p.add_argument("name")                              # required
p.add_argument("-t", "--times", type=int, default=1)  # optional
p.add_argument("--shout", action="store_true")      # on/off flag
args = p.parse_args()

msg = f"Hello {args.name}"
if args.shout:
    msg = msg.upper()
for _ in range(args.times):
    print(msg)
```
```bash
python greet.py Ravi -t 2 --shout    # prints HELLO RAVI twice
python greet.py --help
```
**Practice:** build a calculator with `choices=["add", "sub"]`.
