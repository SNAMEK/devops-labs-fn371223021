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
