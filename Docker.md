# Docker deployment

The project uses Docker Compose with three services:

- `web`: the Django development server
- `db`: PostgreSQL
- `adminer`: optional database administration UI

## Configuration

Create the root `.env` file for Compose:

```dotenv
POSTGRES_PASSWORD=replace-with-a-local-password
INSTANCE_NAME=club1
WEB_PORT=8000
DB_PORT=5432
ADMINER_PORT=8080
```

`INSTANCE_NAME` identifies the instance and is used for its local data and log
directories (`db-data/club1` and `logs/club1`).
`WEB_PORT`, `DB_PORT` and `ADMINER_PORT` are the host ports published by
Compose. The ports inside the containers remain `8000`, `5432` and `8080`.

The root `.env` file is read by Docker Compose. It supplies Compose settings
such as the PostgreSQL container password and the published host ports.
The `src/running_results/.env` file is read by Django inside the web
container. It supplies application settings such as the database name, user,
password, debug mode and secret key. `DB_PASSWORD` in the Django environment
must match `POSTGRES_PASSWORD` in the Compose environment.

Create `src/running_results/.env` for Django. The file is copied to `/app/.env`
when the image is built:

```dotenv
ALLOWED_HOSTS=localhost,127.0.0.1
DB_NAME=postgres
DB_USER=postgres
DB_PASSWORD=replace-with-the-same-password
DEBUG=True
SECRET_KEY=replace-with-a-long-random-value
```

Do not commit either file. Use a strong password and a unique secret key for
any environment that is accessible by other people.

## Start the application

From the repository root:

```bash
docker compose up -d --build
docker compose exec web python manage.py migrate
```

Create an administrator account when needed:

```bash
docker compose exec web python manage.py createsuperuser
```

Open the application at <http://127.0.0.1:8000/> and the administration site
at <http://127.0.0.1:8000/admin/>. Adminer is available at
<http://127.0.0.1:8080/>.

## Run multiple instances

Each instance needs a unique Compose project name, host ports, database data
directory and log directory. Create a separate Compose environment file, for
example `.env.instance-2`:

```dotenv
POSTGRES_PASSWORD=replace-with-a-local-password
INSTANCE_NAME=club2
WEB_PORT=8001
DB_PORT=5433
ADMINER_PORT=8081
```

The value of `INSTANCE_NAME` automatically separates the database and log
directories. Start the second instance with:

```bash
docker compose --env-file .env.instance-2 -p running_results_2 up -d --build
docker compose --env-file .env.instance-2 -p running_results_2 exec web python manage.py migrate
```

The second instance is then available at <http://127.0.0.1:8001/> and Adminer
at <http://127.0.0.1:8081/>.

## Apply code changes

Rebuild after changing Python dependencies or source code:

```bash
docker compose up -d --build
```

After changing models, create and apply migrations from the `src` directory:

```bash
cd src
../env/bin/python manage.py makemigrations
cd ..
docker compose up -d --build
docker compose exec web python manage.py migrate
```

## Useful commands

```bash
docker compose ps                 # service status
docker compose logs -f web        # Django logs
docker compose logs -f db         # PostgreSQL logs
docker compose exec web bash      # shell in the web container
docker compose down               # stop containers
docker compose down -v            # stop and delete Compose volumes
```

The last command deletes database data. Use it only when a complete reset is
intended.

## References

- <https://docs.docker.com/compose/>
- <https://docs.docker.com/compose/django/>
- <https://hub.docker.com/_/postgres/>
