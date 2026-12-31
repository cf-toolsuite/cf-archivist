# cf-archivist

A Spring Boot app with a Vaadin UI. It collects snapshots from [cf-hoover](https://github.com/cf-toolsuite/cf-hoover),
stores them over time, runs saved query policies and emails the results. `docs/` has the guides, linked from
`README.md`.

## Commands

Use Java 25, the version in `pom.xml` (`.sdkmanrc` is older).

```bash
./mvnw --batch-mode -P production verify                    # full build with tests
./mvnw --batch-mode -P production verify -Drdbms=mysql      # MySQL; postgres works too
```

CI skips the tests, so run the first command yourself before a pull request.

## Rules

- The code is in `src/main/java/org/cftoolsuite/cfapp/`. Screens are in `ui/`, and scheduled jobs in `task/`.
- The database schema exists three times: `src/main/resources/db/h2`, `mysql` and `postgresql`. Change all three
  together.
- Database access is reactive (R2DBC). Don't add blocking calls to it.
- When an endpoint or setting changes, update `docs/ENDPOINTS.md` or `docs/CONFIGURATION.md`.
- `scripts/deploy*` and `scripts/destroy*` change a real foundation, and destroy deletes the app and its secrets. Ask
  before running them.
- This repo is public. Never commit a real foundation address, password or token. `config/*.json` and
  `application-*.yml` files are ignored by Git; copy the examples in the docs and keep real values there.
- Dependency updates come from Renovate. Leave them to their own pull requests, unless a security fix needs one.
- Keep the versions pinned for security in `pom.xml`. Don't remove one without checking its advisory.

## Changes

Work on a branch and open a pull request against `main`. CI builds every push, and CodeQL scans pull requests. A release
is started by hand on GitHub, so ask first.
