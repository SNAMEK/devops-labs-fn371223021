# Runbook

> Fill in every TODO with exact commands. / Попълнете всяко TODO с точни команди.

## Start locally / Локално стартиране

TODO

## Check that it works / Проверка, че работи

TODO: which address do you open and what should you see? / кой адрес отваряте и какво трябва да видите?

## Run the tests / Тестове

TODO

## When something breaks / Когато нещо се счупи

TODO: the first three things you check. / първите три неща, които проверявате.

## Run with Docker

### Build the image

```bash
docker build -t notes-api:0.3.0 .
```

### Run the container

```bash
docker run -d --name notes-api -p 8000:8000 notes-api:0.3.0
```

### Check application health

```bash
curl -i http://localhost:8000/health
docker inspect --format '{{.State.Health.Status}}' notes-api
```

### View logs

```bash
docker logs -f notes-api
```

Press Ctrl+C to exit the logs.

### Stop and remove the container

```bash
docker stop notes-api
docker rm notes-api
```

## Run with Compose

From the repository root, copy `.env.example` to `.env` if you do not
already have one. Set a unique URL-safe password before the first start.
Keep `.env` private. The example uses `notes` as both user and database.

```bash
docker compose up -d --build
docker compose ps
curl http://127.0.0.1:8000/version
curl http://127.0.0.1:8000/ready
docker compose logs -f app
```

Wait for the database to be healthy. The API should report version
`0.4.0` and a ready status. Press Ctrl+C to leave the logs.

To inspect the database, run `docker compose --profile tools up -d`.
Open private port 8081 and select PostgreSQL. Use server `db` and the
credentials in `.env`. Open the `notes` table to inspect its rows.

Use `docker compose down` to remove the containers and network while
keeping the named PostgreSQL volume. If Adminer is active, use
`docker compose --profile tools down` to stop all three services.

**Data loss:** `docker compose down -v` also removes the project's
declared named volumes and attached anonymous volumes. Only use it
when the database contents are disposable.

## Deploy a published Notes image

Use the Lab 4 PostgreSQL settings in the local `.env` file.
Sign in to GHCR first if the package is private.

```bash
docker compose -f compose.prod.yaml pull
docker compose -f compose.prod.yaml up -d --no-build --wait
curl -fsS http://localhost:8000/ready
```

To select a release, set `APP_TAG` to its published version.
For a rollback, set it to the full SHA of an earlier successful image.

```bash
export APP_TAG=v0.6.0
docker compose -f compose.prod.yaml pull app
docker compose -f compose.prod.yaml up -d --no-build --wait app
docker compose -f compose.prod.yaml ps
unset APP_TAG
```

After changing the image, check `/ready` and confirm a saved note is
still present. Keep the same Compose project and the `notes_data` volume.
