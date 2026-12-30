# Python Day 126 Notes: AI Evaluation

Evaluate with a fixed **test set**, so you can tell whether a change helped.
```python
cases = [("2+2", "4"), ("Capital of India", "Delhi")]

def fake_model(q):          # replace with a real call
    return {"2+2": "4"}.get(q, "not sure")

score = sum(exp.lower() in fake_model(q).lower() for q, exp in cases)
print(f"{score}/{len(cases)}")   # 1/2
```
Simple matching can mislead. Also check by hand, and measure cost and speed.
**Practice:** add five hard cases.
