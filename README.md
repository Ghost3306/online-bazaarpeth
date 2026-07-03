# E-Commerce Project

This project contains:

- A React frontend in `ecomclient`
- A Django REST API in `server`
- A SQLite development database

## Prerequisites

Install the following before starting:

- Python 3.11 or 3.12
- Node.js 18 or later
- npm

## 1. Run the Django backend

Open PowerShell in the project root:

```powershell
cd server
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

The API will run at `http://127.0.0.1:8000/`.

If PowerShell prevents virtual-environment activation, run this once in the
current terminal and activate it again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

## 2. Run the React frontend

Keep the backend running. Open a second PowerShell terminal in the project
root:

```powershell
cd ecomclient
npm install
npm start
```

The application will open at `http://localhost:3000/`.

## Optional: create a Django administrator

From the `server` directory, with the virtual environment activated:

```powershell
python manage.py createsuperuser
```

Then open `http://127.0.0.1:8000/admin/`.

## Run tests

Backend:

```powershell
cd server
.\.venv\Scripts\Activate.ps1
python manage.py test
```

Frontend:

```powershell
cd ecomclient
npm test
```

## Troubleshooting

- Start the backend on port `8000`; the frontend API URLs use that port.
- Start the frontend on port `3000`; Django allows requests from that origin.
- If database tables are missing, run `python manage.py migrate` in `server`.
- If frontend packages are missing, run `npm install` in `ecomclient`.

