# FastAPI Simple Cafe Menu

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![Uvicorn](https://img.shields.io/badge/uvicorn-4051b5?style=for-the-badge&logo=generic&logoColor=white)
![uv](https://img.shields.io/badge/uv-managed-DE5FE9?style=for-the-badge&logo=astral&logoColor=white)

A simple REST API built with Python and FastAPI, based on this [tutorial](https://medium.com/data-hackers/como-criar-a-sua-primeira-api-em-python-com-o-fastapi-50b1d7f5bb6d).

## 🚀 Features

- Full CRUD support: List all menu items, retrieve specific items, create new entries, and perform updates or deletions.
- Fast and asynchronous performance.
- Auto-generated interactive API documentation.

## 📂 Project Structure
```text
├── .gitignore       # Files ignored by Git (e.g., .venv, __pycache__)
├── .python-version  # Defines the Python version used (read by uv)
├── api.py           # Main FastAPI routes and logic
├── pyproject.toml   # Project metadata and dependencies (uv)
├── uv.lock          # Pinpointed dependency versions
└── README.md        # Project documentation
```

## 🛠️ Installation & Setup

This project uses `uv` for dependency management, if you don't have it installed, refer to the [official documentation](https://docs.astral.sh/uv/getting-started/installation/) for installation.  

To get it running locally:

1. **Clone the repository:**

```bash
git clone https://github.com/renatonfreitas/fastapi-first-app
cd fastapi-first-app
```

2. **Install dependencies:**  

```bash
uv sync
```

3. **Run the API:**

```bash
uv run uvicorn api:app --reload
```

## 📋 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Returns "Hello World" |
| GET | `/list-menu` | Get all menu items |
| GET | `/get-item/{item_id}` | Get a specific menu item by ID |
| GET | `/get-by-name?name={name}` | Search for a menu item by name |
| POST | `/create-item/{item_id}` | Create a new menu item |
| PUT | `/update-item/{item_id}` | Update an existing menu item |
| DELETE | `/delete-item/{item_id}` | Delete a menu item |

### Request/Response Examples

> **💡 Tip:** If curl commands don't work in your terminal, use the interactive Swagger UI at http://127.0.0.1:8000/docs.

**Get all items**
```bash
curl http://127.0.0.1:8000/list-menu
```
Response:
```json
{
  "Menu": [
    {"id": 1, "name": "coffee", "price": 2.5},
    {"id": 2, "name": "cake", "price": 10},
    {"id": 3, "name": "tea", "price": 3.2},
    {"id": 4, "name": "croissant", "price": 5.79}
  ]
}
```

**Get item by ID**
```bash
curl http://127.0.0.1:8000/get-item/1
```
Response:
```json
{
  "Item": {"id": 1, "name": "coffee", "price": 2.5}
}
```

**Search by name**
```bash
curl "http://127.0.0.1:8000/get-by-name?name=coffee"
```

Response:
```json
{
  "Item": {"id": 1, "name": "coffee", "price": 2.5}
}
```

**Create new item**
```bash
curl -X POST "http://127.0.0.1:8000/create-item/5" -H "Content-Type: application/json" -d '{"name":"cappuccino","price":4.5}'
```

Response:
```json
{
  "id": 5,
  "name": "cappuccino",
  "price": 4.5
}
```

**Update item**
```bash
curl -X PUT "http://127.0.0.1:8000/update-item/1" -H "Content-Type: application/json" -d '{"price":3.0}'
```

Response:
```json
[
  {
    "id": 1,
    "name": "coffee",
    "price": 3.0
  }
]
```

**Delete item**
```bash
curl -X DELETE "http://127.0.0.1:8000/delete-item/1"
```

Response:
```json
{
  "Message": "Item deleted successfully"
}
```

### Error Responses

The API returns descriptive error messages:

**Item not found:**
```json
{"Error": "Item does not exist"}
```

**Item already exists:**
```json
{"Error": "Item exists"}
```

## 📖 Documentation

Once the server is running, you can access the interactive docs at:

- **Swagger UI:** http://127.0.0.1:8000/docs  
- **ReDoc:** http://127.0.0.1:8000/redoc

## 📚 What I Learned

- Building RESTful APIs with FastAPI
- Using Pydantic for data validation
- Managing Python projects with `uv`
- Auto-generated API documentation with Swagger/ReDoc

## 🙏 Acknowledgments

Built following the tutorial by [Matheus Vasconcellos](https://medium.com/@matheusvclls) on Medium.