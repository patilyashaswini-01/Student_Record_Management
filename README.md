# Student Record Management

A Django web application for managing student records. It supports viewing,
adding, editing, and deleting student entries.

## Features

- View all student records
- Add a student
- Edit an existing student
- Delete a student
- Django administration interface

## Routes

- `/` - Student list
- `/add/` - Add a student
- `/edit/<student_id>/` - Edit a student
- `/delete/<student_id>/` - Delete a student
- `/admin/` - Django admin

## Requirements

- Python 3
- Django

## Setup and run

From the project directory:

```powershell
cd C:\Users\Dell\Pictures\Student_Record_Management

# If using the included virtual environment
& .\venv\Scripts\Activate.ps1

# Install Django if it is not already installed
python -m pip install django

# Apply database migrations
python manage.py migrate

# Start the development server
python manage.py runserver
```

Then open <http://127.0.0.1:8000/>.

If PowerShell blocks virtual environment activation, run the project directly
with the environment's Python executable:

```powershell
& C:\Users\Dell\Pictures\Student_Record_Management\venv\Scripts\python.exe manage.py migrate
& C:\Users\Dell\Pictures\Student_Record_Management\venv\Scripts\python.exe manage.py runserver
```

## Tests

```powershell
python manage.py test
```
