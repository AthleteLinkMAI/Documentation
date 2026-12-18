# AthleteLink

AthleteLink is a social network for athletes. People find sports games nearby, gather a team, confirm the result of every round together and climb the rating of their sport. This repository holds the documentation of the whole project: the architecture and database diagrams, the Docker Compose file of the complete application and the GitLab job that deploys it.

## Architecture

![Architecture](images/project-architecture.png)

The user works with the frontend, a single-page application in the browser. It sends every request to the API gateway, the only public entry point of the backend. The gateway checks the access token (its signature, the revoked tokens and the bans in Redis) and forwards the request over HTTP to the service that owns the data, passing the caller as the `X-User-Id` and `X-User-Role` headers.

The backend services do not call each other over HTTP. White arrows on the diagram are HTTP calls and database connections, red arrows are Kafka events. Every other service keeps its own database with a local copy of whatever it needs from the others; the gateway and auth share Redis, where auth writes revoked tokens and bans (the denylist). The notification service has no HTTP API and no database: it reads Kafka and sends emails through the external email provider (the blue block).

## Database scheme

![Database scheme](images/project-database-scheme.png)

Every service except notification owns its database. The coloured lines show which data reaches other services through Kafka: accounts go from auth to profile, profile copies message policies and friendships to chat, request sends games and their participants to game and chat.

## Services and repositories

| Part | What it does | Repository | Docker image | Port in compose |
|---|---|---|---|---|
| Frontend | React single-page application, the only thing users see | [frontend](https://gitlab.com/team-anonyms/athelete-link/frontend) | `kekishev/athlete-link-frontend` | 8080 (host 127.0.0.1:18079) |
| API gateway | Public entry point: checks tokens and bans, routes `/api/v1/...` to the services | [api-gateway](https://gitlab.com/team-anonyms/athelete-link/api-gateway) | `kekishev/athlete-link-api-gateway` | 8080 (host 127.0.0.1:18080) |
| Auth service | Accounts, sign-in, JWT access and refresh tokens, sessions, email verification, password reset, bans | [authorisation-service](https://gitlab.com/team-anonyms/athelete-link/authorisation-service) | `kekishev/athlete-link-auth-service` | 8081 |
| Profile service | Public profiles (nickname, name, birthdate, message policy), friends and friend requests | [profile-service](https://gitlab.com/team-anonyms/athelete-link/profile-service) | `kekishev/athlete-link-profile-service` | 8082 |
| Request service | Sports and activity requests (games): creation, places on the map, joining, organizer decisions, start, expiry | [request-service](https://gitlab.com/team-anonyms/athelete-link/request-service) (formerly core-service) | `kekishev/athlete-link-request-service` | 8083 |
| Game service | Round results, votes and disputes, ratings, player statistics, leaderboards and rank tiers | [game-service](https://gitlab.com/team-anonyms/athelete-link/game-service) | `kekishev/athlete-link-game-service` | 8084 |
| Chat service | Private, group and game chats, reports on users and messages | [chat-service](https://gitlab.com/team-anonyms/athelete-link/chat-service) | `kekishev/athlete-link-chat-service` | 8085 |
| Notification service | Sends the emails that other services ask for through Kafka | [notification-service](https://gitlab.com/team-anonyms/athelete-link/notification-service) | `kekishev/athlete-link-notification-service` | none (no HTTP) |

Storage: auth uses PostgreSQL 15 and Redis, request uses PostGIS (PostgreSQL 15 with geometry), profile, game and chat use PostgreSQL 17. The gateway reads the same Redis as auth.

## Kafka topics

| Topic | Producer | Consumers | Content |
|---|---|---|---|
| `users.to.create`, `users.to.update`, `users.to.delete` | auth | profile, request | an account was created, changed (email, role, verification, ban) or deleted |
| `notification.messages` | auth, request | notification | an email to send: verification and password reset codes, reminders about games that were not started |
| `activity.requests.changes` | request | game | a game was started, with its sport, number of rounds and participants |
| `game.replies` | game | request | the status of a game after its results, for example finished |
| `request.participant.changes` | request | chat | a user joined or left a game, so the game chat knows its members |
| `profile.changes` | profile | chat | the message policy of a user (who may write to them) |
| `friends.changes` | profile | chat | a friendship was created or deleted |

The `kafka-init` service of [docker-compose.yaml](docker-compose.yaml) creates all of them with three partitions.

## Run the whole application locally

You need Docker with Docker Compose. The services run from the images on Docker Hub.

```sh
cp .env.example .env    # then replace every CHANGE_ME, any values work locally
docker compose up -d    # the Java services need about two minutes to start
curl http://127.0.0.1:18080/readyz    # 200 when the gateway reaches all five services
```

The API is now at `http://localhost:18080/api/v1/...`, with Swagger UI at `http://localhost:18080/swagger/`. Without the email settings in `.env` the notification service does not start. Read the verification codes from the auth database instead:

```sh
docker compose exec auth-db psql -U postgres -c "select u.email, c.code from email_code c join user_credentials u using (user_id)"
```

The frontend image is built for the server (it lives under `/athletelink/`), so for local work run the frontend from [its repository](https://gitlab.com/team-anonyms/athelete-link/frontend) with `VITE_API_URL=http://localhost:18080`.

To try a change of one service inside the whole application, build its image under the same name and start that service again. Compose uses the local image while `IMAGE_TAG=latest`:

```sh
docker build -t kekishev/athlete-link-profile-service:latest .    # in the service repository
docker compose up -d profile-service                               # here
```

To stop the application or remove it with its data:

```sh
docker compose stop       # stop everything, keep the data
docker compose down -v    # remove the containers and all data
```

Every service repository also explains how to run that service alone, from the IDE, with only its database and Kafka.

## Deployment and CI/CD

The application runs on one server in `/projects/athletelink`. That folder holds `docker-compose.yml` (this repository's [docker-compose.yaml](docker-compose.yaml)) and `.env` with the secrets (see [.env.example](.env.example)). The host nginx serves the frontend under `https://<server>/athletelink/` and sends `/athletelink/api/` to the gateway. Databases, Redis and Kafka are not published outside the Docker network.

Every repository has its own GitLab pipeline. Work goes to `develop` and reaches `main` through merge requests:

1. A merge request runs the tests: Maven in the Java services, Go in the gateway. The frontend has no test job.
2. A push to `main` builds the Docker image, after the tests where the repository has them, and pushes it to Docker Hub as `kekishev/athlete-link-<service>:latest`.
3. Then `deploy-job` runs automatically: it connects to the server over SSH and recreates only that service with `docker compose pull <service> && docker compose up -d --no-deps <service>`.

Every push to `main` of this repository runs its `deploy-job` automatically: it copies `docker-compose.yaml` to the server and runs `docker compose pull && docker compose up -d --remove-orphans`, which brings up the whole application. Containers whose image and settings did not change are left running.

The server runs the tag set in `IMAGE_TAG` in its `.env`. Keep `IMAGE_TAG=latest`, otherwise the deploy jobs pull a pinned tag and change nothing.

### GitLab CI/CD variables

Secrets of the application (JWT secret, database passwords, email) stay in the server's `.env` and are not stored in GitLab. GitLab only needs access to Docker Hub and to the server:

| Variable | Used by | Value |
|---|---|---|
| `DOCKERHUB_LOGIN` | every repository except this one | Docker Hub user that owns the `kekishev/*` images |
| `DOCKERHUB_PASSWORD` | every repository except this one | Docker Hub access token with read and write access (masked) |
| `SSH_REMOTE_HOST` | every repository | address of the server |
| `SSH_PRIVATE_KEY` | every repository | private key whose public key is in `/root/.ssh/authorized_keys` on the server (type Variable, not File) |
| `VITE_API_URL` | frontend | public URL the browser uses for the API, without `/api/v1` |
| `VITE_BASE_PATH` | frontend | sub-path the site is served under, `/athletelink/` |
| `VITE_API_KEY_YANDEX_MAP` | frontend | Yandex Maps JavaScript API key |

The four shared variables can be set once on the `team-anonyms/athelete-link` group instead of in every project.
