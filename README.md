# Student Task Manager API

## Project Overview
The Student Task Manager API is a Python-based REST API developed using the Flask web framework and SQLite database. It allows users to create, view, update, and delete student tasks.

This project was developed as part of the Python Application Development Internship.

## Technologies Used
- Python
- Flask
- Flask-SQLAlchemy
- SQLite
- Marshmallow
- Pytest

## Features
- Create new tasks.
- Retrieve all tasks.
- Retrieve a specific task using its ID.
- Update existing tasks.
- Delete tasks.
- Store task information in an SQLite database.
- Validate incoming task data.

## Project Structure
```text
Student-Task-Manager-API/
│
├── app.py
├── models.py
├── schemas.py
├── requirements.txt
├── README.md
├── learning_notes.md
└── tests/
    └── test_api.py
```

## Installation and Setup

### 1. Clone the repository
```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

### 2. Navigate to the project folder
```bash
cd Student-Task-Manager-API
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the application
```bash
python app.py
```

The API will run at:

`http://127.0.0.1:5000/`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | / | Welcome message |
| POST | /tasks | Create a task |
| GET | /tasks | Get all tasks |
| GET | /tasks/{id} | Get a specific task |
| PUT | /tasks/{id} | Update a task |
| DELETE | /tasks/{id} | Delete a task |

## Database
SQLite is used to store task information.

Each task contains:
- ID
- Title
- Description
- Completion Status

## Testing
API endpoints can be tested using Postman or Python test scripts.

## Learning Outcomes
- Understanding Flask framework fundamentals.
- Creating REST API endpoints.
- Integrating SQLite database with Python.
- Implementing CRUD operations.
- Learning data validation.
- Understanding API development and testing.

## Author
Python Application Development Internship Project.
