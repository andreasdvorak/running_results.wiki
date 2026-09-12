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

# Development setup

This page describes running Django directly on the host. Docker is the
recommended way to run the complete application; see the [Docker guide](Docker).

## Prerequisites

### Debian or Ubuntu

```bash
    . env/bin/activate

```
normal Windows terminal
Python 3.14 is used by the current Docker image. Use a compatible Python
version when running locally.

## Create and activate a virtual environment

Linux:

```bash
python3 -m venv env
source env/bin/activate
```

Windows Command Prompt:
`env\Scripts\Activate.ps1`
```bat
py -m venv env
env\Scripts\activate.bat
```
## stop environment
Windows PowerShell:

```powershell
py -m venv env
env\Scripts\Activate.ps1
```

Install the dependencies after activation:
Install packages only after activating the virtual environment. On Linux:
```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```
    source env/bin/activate
Leave the environment with `deactivate`.
The shell prompt should show `(env)`. Then run the following commands:
## Run Django locally
`python -m pip install --upgrade pip`
Run commands from the `src` directory:
## Install the project requirements
```bash
cd src
python manage.py check
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
`python -m pip install -r requirements.txt`
Open <http://127.0.0.1:8000/> and the administration site at
<http://127.0.0.1:8000/admin/>.

Local execution still needs a reachable PostgreSQL server and a valid `src/.env`.
For a complete local setup, use Docker Compose instead.

## Project commands
https://pypi.org/project/django-bootstrap-static/
Create an application:
Done by requirements.txt
```bash
python manage.py startapp resultsapp
```
https://getbootstrap.com
Create migrations after model changes and apply them:

```bash
python manage.py makemigrations
python manage.py migrate
```
## check version
Run the test suite:

```bash
python manage.py test resultsapp
```
`django-admin startproject running_results`
## Quality checks

Run the configured checks from the repository root:
python manage.py runserver
```bash
./env/bin/pylint src/resultsapp/tests.py
./env/bin/pre-commit run --all-files
```

The Pylint configuration is stored in `.pylintrc`. Do not generate a new
configuration file unless the project configuration is intentionally changed.

## References

 - [Django documentation](https://docs.djangoproject.com/)
 - [django-environ documentation](https://django-environ.readthedocs.io/)
 - [django-bootstrap-static on PyPI](https://pypi.org/project/django-bootstrap-static/)
    ./.pylintrc

