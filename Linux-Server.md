# Linux server deployment

This guide describes how to run Running Results on an Ubuntu or Debian server with Docker Compose.

The guide assumes that the server is reachable via SSH and that a DNS name such as `results.example.org` points to its public IP address.

## Target architecture

- Linux server with Docker Engine and Docker Compose
- `web`: Django application
- `db`: PostgreSQL with persistent storage
- Caddy or Nginx as a reverse proxy with HTTPS
- regular PostgreSQL backups outside the container

Adminer is intended for maintenance only and must not be permanently exposed to the public internet.

The current Compose configuration publishes Adminer on all network interfaces:

```yaml
ports:
  - "${ADMINER_PORT}:8080"
```

Bind the port to localhost instead so that it can only be reached from the
server itself:

```yaml
ports:
  - "127.0.0.1:${ADMINER_PORT}:8080"
```

Recreate the services after changing the Compose file:

```bash
docker compose up -d
```

Adminer is then available only at `127.0.0.1:8080` on the server. To access it
from a local computer, create an SSH tunnel:

```bash
ssh -L 8080:127.0.0.1:8080 <user>@<server>
```

Open `http://127.0.0.1:8080` in the local browser while the SSH connection is
active. Do not add Adminer to the Caddy or Nginx reverse-proxy configuration.

For occasional maintenance, the `ports` section can be removed from the
`adminer` service completely. Adminer will then only be reachable inside the
Docker network. Do not rely only on UFW to protect published Docker ports;
Docker can create firewall rules that bypass the usual UFW path. Binding the
port to `127.0.0.1` or removing the port mapping is the more reliable control.

## Prepare the server

Update the operating system and install Docker:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y ca-certificates curl git
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker "$USER"
```

Log out and back in once so that the new Docker group membership becomes active. Check the installation:

```bash
docker --version
docker compose version
```

Configure a firewall. A public installation normally needs only SSH, HTTP and HTTPS:

```bash
sudo apt install -y ufw
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status
```

## Install the project

Place the project in its own directory:

```bash
sudo mkdir -p /opt/running-results
sudo chown "$USER":"$USER" /opt/running-results
git clone https://github.com/andreasdvorak/running_results.git /opt/running-results
cd /opt/running-results
```

Use a fixed release or branch revision on the server. Do not switch to `main` or `develop` for an update without testing it first:

```bash
git fetch --tags origin
git checkout <release-or-tested-commit>
```

## Set environment variables

Create the Compose configuration in the project directory:

```bash
cat > .env <<'EOF'
POSTGRES_PASSWORD=<strong-password>
INSTANCE_NAME=production
WEB_PORT=8000
DB_PORT=5432
ADMINER_PORT=8080
EOF
```

Create the Django configuration in `src/running_results/.env`:

```dotenv
ALLOWED_HOSTS=results.example.org
DB_NAME=postgres
DB_USER=postgres
DB_PASSWORD=<same-password-as-above>
DEBUG=False
SECRET_KEY=<long-random-value>
```

The two `.env` files must not be committed to Git. Before starting the application, check that no production secrets are present in the repository:

```bash
git status --short
```

## Production server for Django

The current Dockerfile starts `manage.py runserver`. This server is suitable only for development and testing. A production WSGI server must be used before starting the application in production.

Add `gunicorn` to `requirements.txt` and change the Dockerfile command:

```dockerfile
CMD ["gunicorn", "running_results.wsgi:application", "--bind", "0.0.0.0:8000", "--workers", "3"]
```

Rebuild the image afterwards. For larger installations, set `STATIC_ROOT` and include `collectstatic` in the release process.

## First start

Build the images and start the application:

```bash
cd /opt/running-results
docker compose up -d --build
```

Check the service status and logs:

```bash
docker compose ps
docker compose logs --tail=100 web
docker compose logs --tail=100 db
```

Run the migrations and create the administrator account:

```bash
docker compose exec web python manage.py check
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
```

The web container is initially available directly on port 8000. This port must not remain directly accessible from the internet.

## HTTPS with Caddy

Install Caddy by following the official instructions for the distribution in use. Then create `/etc/caddy/Caddyfile`:

```text
results.example.org {
    reverse_proxy 127.0.0.1:8000
}
```

Start or reload Caddy:

```bash
sudo systemctl reload caddy
sudo systemctl status caddy
```

Caddy requests and renews the TLS certificate automatically once DNS and the firewall are configured correctly. Adminer must not be published through the reverse proxy.

## Backups

A running PostgreSQL container is not a backup. Create regular dumps and copy them to another storage location:

```bash
mkdir -p /opt/running-results/backups
docker compose exec -T db pg_dump -U postgres -d postgres -Fc \
  > "/opt/running-results/backups/running_results_$(date +%Y-%m-%d_%H-%M-%S).dump"
```

The backup directory must be replicated outside the server or to an independent backup target. Test a restore regularly. The complete procedure is documented in [Database management](Database-Management).

## Updates

Before every update:

1. Create a database backup.
2. Check out a tested commit.
3. Rebuild the images.
4. Run the migrations.
5. Check the application and logs.

```bash
cd /opt/running-results
docker compose exec -T db pg_dump -U postgres -d postgres -Fc \
  > "/opt/running-results/backups/before-update-$(date +%Y-%m-%d_%H-%M-%S).dump"
git fetch --tags origin
git checkout <new-tested-commit>
docker compose up -d --build
docker compose exec web python manage.py migrate
docker compose exec web python manage.py check
docker compose ps
```

If problems occur, you can switch back to the previous tested commit. Database migrations must be evaluated separately; rolling back the code does not automatically undo a migration that has already been applied.

## Multiple instances

For multiple clubs, each instance can run as a separate Compose project. Each instance needs:

- its own `INSTANCE_NAME`
- its own host ports or reverse-proxy name
- its own data and log directories
- its own secrets
- its own Compose project using `-p`

Example:

```bash
docker compose --env-file .env.club2 -p running_results_club2 up -d --build
docker compose --env-file .env.club2 -p running_results_club2 exec web python manage.py migrate
```

A shared PostgreSQL server with separate databases may use resources more efficiently later. This requires changes to the database configuration and backup strategy.

## Maintenance and troubleshooting

```bash
docker compose ps
docker compose logs -f web
docker compose logs -f db
docker system df
```

Further information is available in [Troubleshooting](Troubleshooting) and [Docker deployment](Docker).

## Security checklist

- `DEBUG=False` is set.
- `SECRET_KEY` and the database password are random and are not in the Git repository.
- PostgreSQL port 5432 is not reachable from the internet.
- Adminer is disabled or available only through a protected maintenance connection.
- HTTP is redirected to HTTPS.
- The Django development server is not used.
- Backups are not stored only on the same server.
- The operating system, Docker, and container images are updated regularly.
