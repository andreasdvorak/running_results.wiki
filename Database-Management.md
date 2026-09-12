# Database management

All database commands below are run from the repository root unless stated
otherwise. The Docker Compose database service is named `db`.

## Migrations

Create migration files after changing Django models:

```bash
docker compose exec web python manage.py makemigrations
```

Apply migrations to the database:

```bash
docker compose exec web python manage.py migrate
```

Do not delete migration files to repair a normal schema change. Migration files
are part of the application source and must be committed.

## Reset development data

To remove all application data while keeping the database container and schema:

```bash
docker compose exec web python manage.py flush
```

The command asks for confirmation and removes data from all Django tables. It
does not remove migration files.

To remove the complete local PostgreSQL data directory, stop Compose first and
make a backup if the data matters:

```bash
docker compose down
sudo rm -rf db-data
docker compose up -d --build
docker compose exec web python manage.py migrate
```

## Database shell

Open a PostgreSQL shell in the database container:

```bash
docker compose exec db psql -U postgres -d postgres
```

Useful Django ORM queries can be run through the application shell:

```bash
docker compose exec web python manage.py shell
```

```python
from resultsapp.models import Member
Member.objects.all()
```

## Backup

Create a PostgreSQL custom-format backup:

```bash
mkdir -p backups

docker compose exec -T db \
  pg_dump -U postgres -d postgres -Fc \
  > "backups/running_results_$(date +%Y-%m-%d_%H-%M-%S).dump"
```

## Restore

Stop the web service before restoring. The restore replaces existing database
objects and data:

```bash
docker compose stop web

cat backups/running_results_YYYY-MM-DD_HH-MM-SS.dump \
  | docker compose exec -T db \
    pg_restore -U postgres -d postgres --clean --if-exists
```

Start the web service and verify the application after the restore:

```bash
docker compose start web
docker compose exec web python manage.py check
```

The SQL dump is the preferred backup. A raw `db-data` archive is only useful
when PostgreSQL is stopped and the exact PostgreSQL version is retained.
