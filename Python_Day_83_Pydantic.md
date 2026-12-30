# Python Day 83 Notes: Pydantic Advanced Validation

A **field validator** checks one value; a **model validator** checks values together.
```python
from pydantic import BaseModel, Field, field_validator, model_validator

class Signup(BaseModel):
    name: str = Field(min_length=2)
    password: str = Field(min_length=8)
    confirm: str

    @field_validator("name")
    @classmethod
    def clean(cls, v):
        return v.strip().title()

    @model_validator(mode="after")
    def same(self):
        if self.password != self.confirm:
            raise ValueError("passwords differ")
        return self

print(Signup(name="ravi", password="secret123", confirm="secret123").name)  # Ravi
```
**Practice:** reject a future birth date.
