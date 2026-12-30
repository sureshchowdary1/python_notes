# Python Day 118 Notes: Prompt Engineering

Give the role, task, context, output format and examples. Test prompts on several inputs.
```python
def prompt(review):
    return f"""Classify the review as positive or negative.
Reply with one word.
Example: "Loved it" -> positive
<review>{review}</review>"""

print(prompt("Very slow delivery"))
```
Tags separate data from instructions but do not fully stop injection.
**Practice:** add a neutral class.
