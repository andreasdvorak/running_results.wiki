# initial setup of the environment
## create a virtual environment
## On Debian/Ubuntu systems
    sudo apt update
    sudo apt install python3 python3-venv python3-pip

## create a virtual environment Linux
`python3 -m venv env`

## create a virtual environment Windows
`python3 -m venv env`

The result is the folder "env"

## activation of virtual environment
Linux
    source env/bin/activate
    . env/bin/activate

normal Windows terminal

`env\Scripts\activate.bat`

Windows PowerShell

`env\Scripts\Activate.ps1`

## stop environment
Linux
`deactivate`

Windows

`env\Scripts\deactivate.bat`

# pip
Install packages only after activating the virtual environment. On Linux:

    source env/bin/activate

The shell prompt should show `(env)`. Then run the following commands:

## Upgrade pip

`python -m pip install --upgrade pip`

## Install the project requirements

`python -m pip install -r requirements.txt`

## Installation django

`python -m pip install django`

## Installation of bootstrap
https://pypi.org/project/django-bootstrap-static/

Done by requirements.txt

https://getbootstrap.com



## check version

`python -m django version`

# Create project

`django-admin startproject running_results`


# Start
python manage.py runserver

http://127.0.0.1:8000/

# Apps

## resultsapp
app to manage the results and the additional data

`python manage.py startapp resultsapp`

## Administration
`http://127.0.0.1:8000/admin`

## Create a superuser
`python manage.py createsuperuser`

## create a data model for python
`python manage.py makemigrations`

## create the database structure
`python manage.py migrate`

Requirements:
* The directories migrations in very app folder
* below the empty file __init__.py


## Python shell
`python manage.py shell`

# Documentation
## django-bootstrap
https://django-bootstrap4.readthedocs.io/en/latest/

## django-environ
https://django-environ.readthedocs.io/en/latest/

# PyLint
Please use PyLint local to reduce bad pull requests, but also every pull request will be checked.

https://learndjango.com/tutorials/pre-commit-django

    sudo apt install pylint

Config file
    ./.pylintrc

Create the config file
    pylint --generate-rcfile > ~/.pylintrc

Remove TODO from "notes=FIXME,XXX,TODO" in .pylintrc

Add objects,id at "generated-members=" in .pylintrc

Run manually for all files
    pylint $(git ls-files '*.py')

Test everything
    pre-commit run --all-files

## Cleanup
To reset the database and caches to this
    rm -rf db-data
    rm logs/*
    rm -rf src/resultsapp/__pycache__
    rm -rf src/resultsapp/migrations/__pycache__
    rm -rf src/running_results/__pycache__

