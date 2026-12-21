# dzangolab/nocodb

A custom Docker image for the Open-source no-code database [NocoDB](https://nocodb.com/) with added support for docker secrets.

## Base image

This image is based on the [nocodb/nocodb:2026.12.0](https://hub.docker.com/layers/nocodb/nocodb/2026.12.0) image.

## Environment variables

The image supports all the [original environment variables](https://nocodb.com/docs/self-hosting/environment-variables) from the base image, with the addition of:

* `DATABASE_HOST` - The PostgreSQL database host
* `DATABASE_NAME` - The database name
* `DATABASE_PASSWORD` - The database password
* `DATABASE_PORT` - The database port (default: none, which lets NocoDB use the PostgreSQL default `5432`)
* `DATABASE_USER` - The database user
* `DZANGOLAB_DOCKER_SECRETS_DEBUG` - A boolean flag for debugging the secret expansion process

The `DATABASE_*` variables are used to construct the `NC_DB` environment variable, unless that variable is present. See [Database credentials](#database-credentials).

## Docker secrets

This image makes use of the [`dzangolab/docker-secrets`](https://github.com/dzangolab/dockerfiles/tree/main/docker-secrets) image.

Any environment variable can be defined via a [Docker secret](https://docs.docker.com/engine/swarm/secrets/) by declaring an environment variable with the `_FILE` suffix. The value of the `_FILE`-suffixed env var should be the path to the Docker secret.

It is recommended that all environment variables representing sensitive values should be declared with a `_FILE` suffix. These include:

* `DATABASE_PASSWORD`
* `NC_ADMIN_PASSWORD`
* `NC_AUTH_JWT_SECRET`
* `NC_DB` (see below)
* `NC_SMTP_PASSWORD`

## Database credentials

You should avoid declaring the full `NC_DB` as an environment variable, as it contains the unencrypted database password.

Note that the `NC_DB` environment variable is still supported, and if defined, it will be used in priority.

Other options available to you, in order of precedence:

### `NC_DB_FILE`

If the `NC_DB_FILE` environment variable is defined, as the path to a Docker secret, the value of that secret will be set as the value of the `NC_DB` environment variable at runtime.

### `DATABASE_PASSWORD_FILE`

If the `DATABASE_PASSWORD_FILE` environment variable is defined, as the path to a Docker secret, the value of that secret will be set as the value of the `DATABASE_PASSWORD` environment variable.

This will be used, in conjunction with the other `DATABASE_*` environment variables, to define the `NC_DB` environment variable at runtime, as `pg://<DATABASE_HOST>:<DATABASE_PORT>?u=<DATABASE_USER>&p=<DATABASE_PASSWORD>&d=<DATABASE_NAME>`. The port is optional.

`NC_DB` is only built when `DATABASE_PASSWORD` is set. In that case, `DATABASE_HOST`, `DATABASE_NAME` and `DATABASE_USER` are required, and the container exits if any of them is missing. If neither `NC_DB` nor `DATABASE_PASSWORD` is set, NocoDB falls back to its default SQLite database.

### Special characters in passwords

When the `NC_DB` is built from `DATABASE_PASSWORD`, the password is percent-encoded, so it may contain any character except a backslash (`\`), which the start script's encoder reads as an escape character. The other `DATABASE_*` values are used as is, so `DATABASE_USER` should not contain `&`, `?`, `=`, `#` or `%`.

If you supply `NC_DB` (or `NC_DB_FILE`) yourself, you must percent-encode the user and password. To be safe, percent-encode every character that is not a letter, a digit, `-`, `.`, `_` or `~`.

## Usage

### Create Docker secrets

Create a Docker secret for each sensitive credential:

```bash
printf "secret jwt secret" | docker secret create nocodb-jwt-secret -
printf "secret database password" | docker secret create nocodb-password -
```

### Docker compose

Create a `docker-compose.yml` file as per below:

```yaml
secrets:
  nocodb-jwt-secret:
    file: nocodb-jwt-secret
  nocodb-password:
    file: nocodb-password

services:
  nocodb:
    environment:
      - DATABASE_HOST=postgres
      - DATABASE_NAME=nocodb
      - DATABASE_PASSWORD_FILE=/run/secrets/nocodb-password
      - DATABASE_USER=nocodb
      - DZANGOLAB_DOCKER_SECRETS_DEBUG=1
      - NC_AUTH_JWT_SECRET_FILE=/run/secrets/nocodb-jwt-secret
    image: dzangolab/nocodb:local
    ports:
      - 8080:8080
    restart: unless-stopped
    secrets:
      - nocodb-jwt-secret
      - nocodb-password
    volumes:
      - data:/usr/app/data

volumes:
  data:
```

Run `docker-compose up -d`
