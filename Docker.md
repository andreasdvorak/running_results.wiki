# Tuturials
https://docs.docker.com/compose/

https://docs.docker.com/compose/django/

# Postgres
https://hub.docker.com/_/postgres/

`pip install psycopg2`

`python -m pip freeze > requirements.txt`

settings.py

DATABASES = {

    'default': {

        'ENGINE': 'django.db.backends.postgresql',

        'NAME': 'postgres',

        'USER': 'postgres',

        'PASSWORD': 'hunter2',

        'HOST': 'db'

    }

}

Test docker
'docker build .'

run docker-compose

'docker-compose up'

'docker-compose down'

run docker-compose with a special yml file

'docker-compose -f docker-compose-deploy.yml up [--build]'

'docker-compose exec web python manage.py migrate'

'docker-compose exec web python manage.py createsuperuser'