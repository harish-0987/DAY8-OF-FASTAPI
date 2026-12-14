# DAY8-OF-FASTAPI

## 3. What is Uvicorn?

**Uvicorn** is a fast, lightweight ASGI (Asynchronous Server Gateway Interface) web server for Python, built on `uvloop` and `httptools`.
It is used to run FastAPI applications in both development and production—for example:

```bash
uvicorn main:app --reload
```

## 4. What is Pydantic?

**Pydantic** is a Python data validation and settings management library powered by standard Python type hints.
FastAPI uses Pydantic to validate incoming request data, convert compatible types automatically, serialize responses, and generate OpenAPI schemas for interactive docs.

## 5. What is BaseModel?

**`BaseModel`** is the core Pydantic class you inherit from to define structured data models (such as request bodies and response schemas) in FastAPI.

```python
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    price: float
    in_stock: bool = True
```
