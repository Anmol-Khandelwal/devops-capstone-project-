## Useful commands

### Activate the Python 3.9 virtual environment

```bash
source ~/venv/bin/activate
```

### Installing Python dependencies

```bash
make install
```

### Starting the Postgres Docker container

```bash
make db
```

You can use the `docker ps` command to make sure that postgres is up and running.

## Project layout
├── service         <- microservice package

│   ├── common/     <- common log and error handlers

│   ├── config.py   <- Flask configuration object

│   ├── models.py   <- code for the persistent model

│   └── routes.py   <- code for the REST API routes

├── setup.cfg       <- tools setup config

└── tests                       <- folder for all of the tests

├── factories.py            <- test factories

├── test_cli_commands.py    <- CLI tests

├── test_models.py          <- model unit tests
## Data Model

The Account model contains the following fields:

| Name         | Type        | Optional |
|--------------|-------------|----------|
| id           | Integer     | False    |
| name         | String(64)  | False    |
| email        | String(64)  | False    |
| address      | String(256) | False    |
| phone_number | String(32)  | True     |
| date_joined  | Date        | False    |

## Your Task
Complete this microservice by implementing REST APIs for READ, UPDATE, DELETE, and LIST while maintaining 95% code coverage.

## Author
John Rofrano, Senior Technical Staff Member, DevOps Champion, @ IBM Research, and Instructor @ Coursera

## License
Licensed under the Apache License. See LICENSE
