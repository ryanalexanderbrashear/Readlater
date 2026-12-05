# readlater

A personal read-later service (save a URL, fetch and store the page, tag it,
search it, get a weekly digest), built by Alex to relearn backend Java. The
plan, milestones and progress are in [`PLAN.md`](PLAN.md).

## Read the ground rules first

`PLAN.md`'s **Ground rules** govern every session here. The one that matters
most: **Alex writes the code.** Review, explain, and unblock after about 20
minutes of being stuck, but don't hand over finished files. Being learned
matters more than being done.

Commits go straight to `main`, one or more per session, because the git log is
the progress log. Configuration and tooling changes are the exception: they go
through a pull request.

## Tech

| Area | Choice |
| --- | --- |
| Language | Java 21, pinned in `.java-version` and `pom.xml`'s `java.version` (keep them equal) |
| Build | Maven 3.9.16 through the wrapper (`./mvnw`) |
| Framework | Spring Boot 4.1.1 |
| Database | Postgres 17 from `compose.yaml`, on port **5433**; schema owned by Flyway (`src/main/resources/db/migration`), with Hibernate set to `validate` |
| Tests | JUnit 5; `./mvnw test`. Every test so far starts a Spring context that needs Postgres |
| CI | GitHub Actions (`.github/workflows/ci.yml`): `./mvnw -B verify` against a Postgres 17 service on port 5433 |

## Running it

```bash
docker compose up -d     # Postgres on localhost:5433
./mvnw spring-boot:run   # the app; GET http://localhost:8080/health
./mvnw test              # needs the database up
```
