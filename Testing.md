# Test cases

This page explains how to run and extend the automated tests for the
`resultsapp` Django application.

## What is covered?

The tests are located in:

```text
src/resultsapp/tests.py
```

The current test class is `AgeGroupTestCase`. It verifies that an age group
can be created in the test database and retrieved with the expected values:

| Test | Purpose |
| --- | --- |
| `test_show_age_group` | Confirms that age `50` is retrieved with the male label `M50` and the female label `W50`. |

Each test run uses a separate temporary Django test database. Test data is
therefore isolated from the development database and is removed when the
test run finishes.

## Prerequisites

Make sure that:

1. Docker and Docker Compose are installed.
2. The project `.env` files are configured as described in the project
   [README](https://github.com/andreasdvorak/running_results#quick-start).
3. The Python virtual environment is available in `env/` when running tools
   directly on the host.

## Run the tests with Docker

The project uses PostgreSQL, and the database service is named `db` in
`docker-compose.yml`. Running the test inside the web container ensures that
the hostname `db` can be resolved correctly.

From the repository root, start the database and run the application tests:

```bash
docker compose up -d db
docker compose run --rm --build web python manage.py test resultsapp
```

The `--build` option ensures that the latest source code is included in the
container image. Once the image is up to date, it can be omitted:

```bash
docker compose run --rm web python manage.py test resultsapp
```

A successful run looks similar to this:

```text
Found 1 test(s).
System check identified no issues (0 silenced).
.
----------------------------------------------------------------------
Ran 1 test in ...s

OK
```

Stop the services when they are no longer needed:

```bash
docker compose down
```

## Run the tests locally

The local virtual environment can run Django commands, but the configured
database host is `db`, which is normally only available inside the Docker
network. Therefore, local test execution requires the database host to be
reachable from the host system or a separate local-test database
configuration.

To run the test when that database configuration is available:

```bash
source env/bin/activate
cd src
python manage.py test resultsapp
```

## Run a specific test

Run only the `AgeGroupTestCase` class:

```bash
docker compose run --rm web python manage.py test resultsapp.tests.AgeGroupTestCase
```

Run only the retrieval test:

```bash
docker compose run --rm web python manage.py test resultsapp.tests.AgeGroupTestCase.test_show_age_group
```

## Add a new test

Add new test methods to `src/resultsapp/tests.py` or create a separate test
module in the same application. Test methods must start with `test_` so that
Django's test runner discovers them automatically.

For database-backed tests, create the required objects in `setUp()` or inside
the test itself, then use Django assertions to describe the expected result:

```python
from django.test import TestCase

from .models import AgeGroup


class AgeGroupTestCase(TestCase):
	def setUp(self):
		AgeGroup.objects.create(
			age=50,
			age_group_m="M50",
			age_group_w="W50",
		)

	def test_show_age_group(self):
		age_group = AgeGroup.objects.get(age=50)

		self.assertEqual(age_group.age_group_m, "M50")
		self.assertEqual(age_group.age_group_w, "W50")
```

Keep tests focused on one behavior and use descriptive names. Every test
should pass on its own and should not depend on the order in which tests are
executed.

## Check the test file with Pylint

From the repository root, run:

```bash
./env/bin/pylint src/resultsapp/tests.py
```

The command should finish with a `10.00/10` rating. In particular, every test
method should have a short docstring, assertion methods must receive the
values they compare, and variables created by a test should be used.

## Troubleshooting

### `could not translate host name "db"`

The test was started on the host while Django is configured to use the Docker
service name `db`. Run the test through Docker instead:

```bash
docker compose up -d db
docker compose run --rm --build web python manage.py test resultsapp
```

### The test database cannot be created

Check that the database container is running and healthy:

```bash
docker compose ps
docker compose logs db
```

If necessary, restart the database service:

```bash
docker compose down
docker compose up -d db
```
