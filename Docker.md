# Docker deployment

The project uses Docker Compose with three services:

- `web`: the Django development server
- `db`: PostgreSQL
- `adminer`: optional database administration UI

## Configuration

Create the root `.env` file for Compose:

```dotenv
POSTGRES_PASSWORD=replace-with-a-local-password
```

Create `src/.env` for Django. The file is copied to `/app/.env` when the image
is built:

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
