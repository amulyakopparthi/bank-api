# Banking Management REST API

A backend banking system built using FastAPI that allows users to create accounts, deposit money, withdraw money, transfer funds, and check balances.

## Live API

https://bank-api-uq3x.onrender.com/docs

## GitHub Repository

https://github.com/amulyakopparthi/bank-api

---

## Tech Stack

- Python
- FastAPI
- SQLAlchemy
- SQLite
- JWT Authentication
- Passlib (Bcrypt)
- Uvicorn
- Pydantic
- Render Deployment

---

## Features

- User registration and login
- Secure authentication using JWT tokens
- Password hashing using bcrypt
- Account creation
- Deposit money
- Withdraw money
- Transfer money between accounts
- Balance check
- RESTful API endpoints
- Interactive API documentation

---

## API Documentation

FastAPI automatically generates Swagger documentation.

Open in browser:

https://bank-api-uq3x.onrender.com/docs

---

## Project Structure

```
bank-api/
│
├── main.py          # FastAPI application entry point
├── models.py        # Database models
├── schemas.py       # Pydantic schemas
├── database.py      # Database connection
├── auth.py          # JWT authentication logic
├── requirements.txt # Project dependencies
└── bank.db          # SQLite database
```

---

## How to Run the Project Locally

### Step 1

Clone the repository

```
git clone https://github.com/amulyakopparthi/bank-api.git
```

### Step 2

Navigate to the project folder

```
cd bank-api
```

### Step 3

Install dependencies

```
pip install -r requirements.txt
```

### Step 4

Run the server

```
uvicorn main:app --reload
```

### Step 5

Open API docs

```
http://127.0.0.1:8000/docs
```

---

## Deployment

This project is deployed on Render.

Live API:

https://bank-api-uq3x.onrender.com

---

## Author

Amulya Kopparthi  
Backend Developer (Python | FastAPI)
