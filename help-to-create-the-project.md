# inital setup of the environment
## create a virtual environment
`pip install virtualenv`

## create a virtual environment
`python3 -m venv env`

The result is the folder "env"

## activation of virtual environment
normal Windows terminal
`env\Scripts\activate.bat`
Windows PowerShell
`env\Scripts\Activate.ps1`

## stop environment
env\Scripts\deactivate.bat

# Installation django
`python -m pip install --upgrade pip`
`python -m pip install django`

check version
python -m django version

----
# Projekt erstellen
django-admin startproject running_results

Starten
python manage.py runserver

Aufrufen
http://127.0.0.1:8000/

# user App erstellen
python manage.py startapp user

----
# Administration
http://127.0.0.1:8000/admin

# Erstelllung von einem superuser
python manage.py createsuperuser
admin -> admin

# aus dem Datenmodel wird die Datenbank aufgebaut
python manage.py makemigrations
python manage.py migrate
# dafür muss das Verzeichnis migrations und darunter die leere Datei __init__.py existieren

# Python shell
python manage.py shell