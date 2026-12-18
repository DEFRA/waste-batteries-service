# waste-batteries-service

Shared local setup for **Batteries EPR**.

This repository is not a CDP service. Nothing here is built, published, or
deployed. It is the place for setup that the batteries services share on a
developer machine.

It may later expand to hold more shared tooling, e.g. a site for manual testing
in a non-live CDP environment.

- [Repositories](#repositories)
- [Running the services locally](#running-the-services-locally)
- [Licence](#licence)
  - [About the licence](#about-the-licence)

## Repositories

Clone this repository next to the service repositories:

```
../waste-batteries-reg-frontend      ../waste-batteries-reg-backend
../waste-batteries-submit-frontend   ../waste-batteries-submit-backend
../waste-batteries-obligations-fe    ../waste-batteries-obligations-be
../waste-batteries-admin-panel-fe    ../batteries-journey-tests
```

| Role                  | Repository                         |
| --------------------- | ---------------------------------- |
| Registration frontend | `waste-batteries-reg-frontend`     |
| Submissions frontend  | `waste-batteries-submit-frontend`  |
| Obligations frontend  | `waste-batteries-obligations-fe`   |
| Admin frontend        | `waste-batteries-admin-panel-fe`   |
| Registration backend  | `waste-batteries-reg-backend`      |
| Submissions backend   | `waste-batteries-submit-backend`   |
| Obligations backend   | `waste-batteries-obligations-be`   |
| Journey tests         | `batteries-journey-tests`          |

[`compose.yml`](compose.yml) in this repository is the shared local stack.
Each service repository still has its own `compose.yml` for that service, and
`batteries-journey-tests` has another for the test run. Run one Compose
project at a time. They publish the same host ports.

## Running the services locally

[`compose.yml`](compose.yml) is the shared development stack (project
`batteries-dev`). It starts one MongoDB, one Redis, one floci and one Defra ID
stub. App containers are separate profiles. Leave a service out of the `up`
when you are debugging it: the IDE and the containers use the same host port.

Docker Compose v2 is required. Service images are built from the sibling
checkouts above.

When the services run together, each one uses these ports. `npm run dev` and
`dotnet run` bind the port for that service.

| Service      | UI   | API  |
| ------------ | ---- | ---- |
| Registration | 3000 | 8085 |
| Submissions  | 3001 | 8086 |
| Obligations  | 3002 | 8087 |
| Admin panel  | 3003 | n/a  |

The Compose profile for each of those ports:

| Service          | URL                   | Profile          |
| ---------------- | --------------------- | ---------------- |
| Registration UI  | http://localhost:3000 | `reg-fe`         |
| Submissions UI   | http://localhost:3001 | `submit-fe`      |
| Obligations UI   | http://localhost:3002 | `obligations-fe` |
| Admin UI         | http://localhost:3003 | `admin-fe`       |
| Registration API | http://localhost:8085 | `reg-be`         |
| Submissions API  | http://localhost:8086 | `submit-be`      |
| Obligations API  | http://localhost:8087 | `obligations-be` |

`npm run dev` / `dotnet run` bind those ports. Swagger is `/swagger` on each
API. Obligations calls submissions at `http://localhost:8086`. Admin signs in
against the Entra stub on http://localhost:3210, which the infra profile
starts. Sessions in `npm run dev` stay in memory. A containerised UI uses the
shared Redis.

From this repository:

```bash
docker compose --profile infra up --wait    # databases, floci, Defra ID, Entra stub
docker compose down
```

Add a profile for each app you want in Docker instead of the IDE. The first
build of a backend image runs that image's tests, so it is slow.

```bash
# Submissions UI in the IDE, its API in Docker
docker compose --profile infra --profile submit-be up --build --wait
cd ../waste-batteries-submit-frontend && npm run dev

# Submissions UI and API both in the IDE. One database, not two.
docker compose --profile infra up --wait

# Submissions UI, submissions API and obligations API all in the IDE.
# Creating a POM submission publishes to floci. The queue
# waste_batteries_obligations_pom_submission_evts_queue receives it.
# Obligations does not consume that queue yet; it can already call submissions.
docker compose --profile infra up --wait

# Every UI and API in Docker
docker compose \
  --profile infra \
  --profile reg-be --profile submit-be --profile obligations-be \
  --profile reg-fe --profile submit-fe --profile obligations-fe \
  --profile admin-fe \
  up --build --wait
```

Cookies set for `localhost` are shared across these ports. Sign in to one UI
at a time, or the session cookie from another UI is sent as well.

`batteries-journey-tests` keeps its own Compose file, which publishes the
submissions API on 8085. API journey tests against this stack need the
submissions port:

```bash
SUBMISSIONS_BACKEND_URL=http://localhost:8086 npm run test:local
```

Run that command from `batteries-journey-tests`.

## Licence

THIS INFORMATION IS LICENSED UNDER THE CONDITIONS OF THE OPEN GOVERNMENT LICENCE found at:

<http://www.nationalarchives.gov.uk/doc/open-government-licence/version/3>

The following attribution statement MUST be cited in your products and applications when using this information.

> Contains public sector information licensed under the Open Government licence v3

### About the licence

The Open Government Licence (OGL) was developed by the Controller of Her Majesty's Stationery Office (HMSO) to enable
information providers in the public sector to license the use and re-use of their information under a common open
licence.

It is designed to encourage use and re-use of information freely and flexibly, with only a few conditions.
