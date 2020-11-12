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

# pip versions
## freeze the dependencies to a requirements file.

`pip freeze > requirements.txt`

## install the requirements on the destination host
`pip install -r requirements.txt`

# Installation django
`python -m pip install --upgrade pip`

`python -m pip install django`

check version
python -m django version

# Projekt erstellen
django-admin startproject running_results

# Installation of bootstrap
https://pypi.org/project/django-bootstrap-static/

`pip install django-bootstrap-static`

https://getbootstrap.com

# Start
python manage.py runserver

http://127.0.0.1:8000/

# Apps
## distances
app to manage distances

`python manage.py startapp distances`

## events
app to manage events

`python manage.py startapp events`

## member
app to manage the member of the club wit running results

`python manage.py startapp member`

## pages
app to manage home, help, etc.

`python manage.py startapp pages`

## agegroups
app to manage the agegroups

`python manage.py startapp agegroups`

## results
app to manage the results

`python manage.py startapp results`

## Administration
`http://127.0.0.1:8000/admin`

## Erstelllung von einem superuser
`python manage.py createsuperuser`


## aus dem Datenmodel wird die Datenbank aufgebaut
`python manage.py makemigrations`

`python manage.py migrate`

Requirements:
* The directories migrations in very app folder
* below the empty file __init__.py


## Python shell
`python manage.py shell`

## delete the database
To create an empty database delete the following files in very app
* `migrations/__pycache__`
* `migrations/0*`

Delete the database file
* db.sqlite3