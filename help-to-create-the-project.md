#inital setup
##create a virtual environment
`pip install virtualenv`

###create a virtual environment
`python3 -m venv env`

The result is the folder "env"

###  Aktivierung von env
# normales
env\Scripts\activate.bat
# bei einer Windows PowerShell
.\env\Scripts\Activate.ps1

# myenv verlassen
env\Scripts\deactivate.bat

#Interpreter auswählen
View > Command Palette

#Install django
python -m pip install --upgrade pip
python -m pip install django

# Version prüfen
python -m django version

#Projekt erstellen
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

#Erstelllung von einem superuser
python manage.py createsuperuser
admin -> admin

# aus dem Datenmodel wird die Datenbank aufgebaut
python manage.py makemigrations
python manage.py migrate
# dafür muss das Verzeichnis migrations und darunter die leere Datei __init__.py existieren

# Python shell
python manage.py shell