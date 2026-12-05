# readlater

A personal read-later service: save a URL, fetch and store the page, tag it,
search it, and get a weekly digest of what you didn't get to. It's being built
to relearn backend Java. [`PLAN.md`](PLAN.md) has the milestones and progress.

So far it has a health endpoint and the article and tag schema. Most of the
rest is still to come.

## Requirements

- Java 21 (`.java-version`)
- Docker, for the Postgres database

Maven comes with the repository as the wrapper, `./mvnw`.

## Running it

```bash
docker compose up -d     # Postgres 17 on localhost:5433
./mvnw spring-boot:run   # starts the app on http://localhost:8080
curl localhost:8080/health
```

## Tests

```bash
./mvnw test
```

The tests need the database from `docker compose up -d`. CI runs
`./mvnw -B verify` on every push to `main` and on every pull request.

## License

[MIT](LICENSE)
