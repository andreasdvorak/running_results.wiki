# Tuturials
https://docs.docker.com/compose/

https://docs.docker.com/compose/django/

# Postgres
https://hub.docker.com/_/postgres/

The PostgreSQL dependency is in `requirements.txt` with `psycopg2-binary`.

settings.py
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'postgres',
        'USER': 'postgres',
        'PASSWORD': 'hunter2',
        'HOST': 'db'
    }
}
```

# Start the application
The source code and `requirements.txt` are copied into the image during the build.
After changing `requirements.txt`, rebuild the image before starting the containers:

    docker compose up -d --build

The `web` container waits until PostgreSQL is ready. Apply the Django migrations after
the first start or after adding new migration files:

    docker compose exec web python manage.py migrate

Create an administrator account when needed:

    docker compose exec web python manage.py createsuperuser

The application is available at http://127.0.0.1:8000/ and the administration at
http://127.0.0.1:8000/admin/.

When changing Django models, create migration files locally from the `src` directory,
then rebuild the image and apply the migrations:

    python manage.py makemigrations
    docker compose up -d --build
    docker compose exec web python manage.py migrate

# Docker commands
Build the Docker container image again.
    docker build -t running_results-web .

In case of problems to see more output
    DOCKER_BUILDKIT=0 docker image build -t running_results-web .

Show all docker container that are running
    docker ps

Show all docker container
    docker ps -a

Show diff of file operations in an image
    docker diff 921fd93e507d

Show log of a container
    docker logs -t 8adb0bb101c1
    docker logs -f 8adb0bb101c1

Stop a container
    docker kill 8adb0bb101c1
    docker stop 8adb0bb101c1

Show CPU of the container
    docker stats

Remove container
    docker rm [-f] 8adb0bb101c1

Clean up unused images
    docker image prune

List all images
    docker images -a

Remove image
    docker rmi <id>

Clean up unused volumes
    docker volume prune

## Docker compose commands
run docker compose
    docker compose up
    docker compose down

run docker compose with a special yml file
    docker compose -f docker-compose.yml up [--build]

Start containers in the background with `-d` (detach):
    docker compose up -d

Open bash in container
    docker exec -it <container-name> bash

Show size of docker
    docker system df

Inspect images
    docker inspect <container-id>

# Backup
## Postgres
    docker ps
    docker exec <container id> /usr/bin/pg_dump -U postgres postgres > backup.sql

## env files
    docker cp <container id>:/app/.env env_1
    docker cp <container id>:/app/running_results/.env env_2
