# Troubleshooting

## Check service status

```bash
docker compose ps
docker compose logs --tail=100 web
docker compose logs --tail=100 db
```

## The web container does not start

Rebuild the image after changing dependencies or source files:

```bash
docker compose up -d --build
```

Check the Django configuration and migrations:

```bash
docker compose exec web python manage.py check
docker compose exec web python manage.py migrate
```

## `could not translate host name "db"`

The command was probably run on the host while Django is configured for the
Docker network. Run it through Compose:

```bash
docker compose run --rm web python manage.py test resultsapp
```

## The database is not ready

Wait for the health check and inspect the database logs:

```bash
docker compose ps
docker compose logs db
```

Restart only the database service if necessary:

```bash
docker compose restart db
```

## View application logs

The `logs` directory is mounted into the web container. Read it directly from
the repository root:

```bash
ls -la logs
tail -f logs/<log-file>
```

## Complete local reset

This deletes the local PostgreSQL data. Make a backup first if the data is
needed:

```bash
docker compose down
sudo rm -rf db-data
docker compose up -d --build
docker compose exec web python manage.py migrate
```


