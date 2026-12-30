# Python Day 125 Notes: Function and Tool Calling

The model **asks** for a function; your code checks and runs it, then returns the result.
```python
import json, os
from openai import OpenAI
client, model = OpenAI(), os.environ["OPENAI_MODEL"]
tools = [{"type": "function", "name": "add", "description": "Add numbers",
  "parameters": {"type": "object", "required": ["a", "b"],
    "properties": {"a": {"type": "number"}, "b": {"type": "number"}}}}]
r = client.responses.create(model=model, input="Add 4 and 5", tools=tools)
results = []
for item in r.output:
    if item.type == "function_call" and item.name == "add":
        args = json.loads(item.arguments)
        results.append({"type": "function_call_output", "call_id": item.call_id,
                        "output": str(args["a"] + args["b"])})
if results:
    r = client.responses.create(model=model, previous_response_id=r.id,
                                input=results, tools=tools)
print(r.output_text)
```
Require confirmation for risky actions.
**Practice:** add a `multiply` tool.
