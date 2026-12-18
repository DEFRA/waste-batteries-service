# waste-batteries-service

Shared local setup for **Batteries EPR**.

This repository is not a CDP service. Nothing here is built, published, or
deployed. It is the place for setup that the batteries services share on a
developer machine.

It may later expand to hold more shared tooling, e.g. a site for manual testing
in a non-live CDP environment.

- [Repositories](#repositories)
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

Each service repository still has its own `compose.yml` for that service.
Run one Compose project at a time. They publish the same host ports.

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
