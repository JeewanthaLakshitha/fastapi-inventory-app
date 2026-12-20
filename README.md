# FastAPI Inventory Management System

A clean, full-stack Inventory Management web application built with **FastAPI**, **SQLAlchemy**, and **SQLite**. It provides a complete RESTful API for CRUD operations alongside a lightweight, responsive HTML/JavaScript frontend.

## Features
- **Add Items:** Create new inventory items with name, price, and quantity.
- **View & Search:** Browse all items in a responsive table and filter items dynamically by name.
- **Edit & Update:** Load existing items back into the form to update details in real time.
- **Delete Items:** Remove items with a confirmation prompt.
- **Interactive API Docs:** Built-in Swagger UI available at `/docs` for testing all endpoints.

## Tech Stack
- **Backend:** FastAPI (Python)
- **Database & ORM:** SQLite, SQLAlchemy
- **Validation:** Pydantic v2
- **Frontend:** Vanilla HTML, CSS, JavaScript (`fetch` API)
- **ASGI Server:** Uvicorn

## Project Structure

```text
python_Fast_api/
├── app/
│   ├── database.py      # SQLAlchemy engine, session & Base setup
│   ├── models.py        # Database table model (Item)
│   ├── routes.py        # FastAPI APIRouter endpoints (/items)
│   ├── schemas.py       # Pydantic request/response schemas
│   └── utils.py         # Database CRUD helper functions
├── index.html           # Frontend UI
├── main.py              # FastAPI app entry point
├── requirements.txt     # Python dependencies
├── .gitignore           # Ignored files for Git
└── README.md            # Project documentation
```

## API Endpoints

| Method | Endpoint | Description | Status Code |
| :--- | :--- | :--- | :--- |
| `GET` | `/items` | List all items (supports `?search=` query) | `200 OK` |
| `GET` | `/items/{item_id}` | Retrieve a single item by ID | `200 OK` / `404` |
| `POST` | `/items` | Create a new inventory item | `201 Created` |
| `PUT` | `/items/{item_id}` | Update an existing item | `200 OK` / `404` |
| `DELETE` | `/items/{item_id}` | Delete an item by ID | `204 No Content` / `404` |

### Request Body Schema (`ItemCreate`)
```json
{
  "name": "Earphone",
  "price": 12300.0,
  "quantity": 53
}
```

## Screenshots

### Inventory Web UI
![Inventory UI](screenshots/Ui_frontend.png)

### Swagger API Documentation
![Swagger Docs](screenshots/Swagger_docs.png)

## Getting Started

Follow these steps to run the project locally on your machine:

### 1. Clone the repository
```bash
git clone https://github.com/JeewanthaLakshitha/fastapi-inventory-app.git
cd YOUR_REPO_NAME
```

### 2. Create and activate a virtual environment
```bash
# Windows
python -m venv env
env\Scripts\activate

# macOS / Linux
python3 -m venv env
source env/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the application
```bash
python main.py
```
Or using Uvicorn directly:
```bash
uvicorn main:app --reload
```

### 5. Open in browser
- **Web App:** `http://127.0.0.1:8000`
- **API Docs (Swagger UI):** `http://127.0.0.1:8000/docs`

## How It Works (Architecture Flow)
1. **`main.py`** initializes the SQLite database tables (`Base.metadata.create_all`), registers the `items` router, and serves `index.html` at `/`.
2. **`index.html`** communicates with the backend using JavaScript `fetch()` calls to `/items`.
3. **`app/routes.py`** receives HTTP requests, validates data with **`app/schemas.py`**, and injects a database session from **`app/database.py`**.
4. **`app/utils.py`** runs SQLAlchemy queries against the `Item` model defined in **`app/models.py`** and returns JSON responses back to the UI.