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

# pip
## Upgrade pip

`python -m pip install --upgrade pip`

## Installation django

`python -m pip install django`

## Installation of bootstrap
https://pypi.org/project/django-bootstrap-static/

`pip install django-bootstrap-static`

https://getbootstrap.com

## Postgres
https://hub.docker.com/_/postgres/

`pip install psycopg2`

## freeze the dependencies to a requirements file.

`python -m pip freeze > requirements.txt`

## install the requirements on the destination host
`python -m pip install -r requirements.txt`


## check version

`python -m django version`

# Create project

`django-admin startproject running_results`


# Start
python manage.py runserver

http://127.0.0.1:8000/

# Apps
`python manage.py startapp pages`

## resultsapp
app to manage the results and the additional data

`python manage.py startapp resultsapp`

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