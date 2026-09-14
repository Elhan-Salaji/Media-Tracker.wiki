# Architecture Decision Records

An ADR records one significant decision: the situation that forced it, the choice the team made, and what the project lives with as a result. You can read here why Media Tracker looks the way it does. When a decision changes, a new record supersedes the old one, and the old one stays on this page.

Until #8 the repository held a single German stub, `docs/architecture/ADRs/ADR 01.md`. The records now live on this page, in English, with the schema Status, Context, Decision, Consequences.

## Index

| ADR | Decision | Status |
| :--- | :--- | :--- |
| [0001](#adr-0001-mongodb-as-the-database) | MongoDB as the database | Accepted |
| [0002](#adr-0002-one-search-provider-per-media-type) | One search provider per media type | Accepted |
| [0003](#adr-0003-jwt-in-httponly-cookies-with-refresh-token-rotation) | JWT in HttpOnly cookies with refresh token rotation | Accepted |
| [0004](#adr-0004-package-by-feature-in-the-backend) | Package by feature in the backend | Accepted |
| [0005](#adr-0005-git-flow-with-develop-and-issue-branches) | Git flow with `develop` and issue branches | Accepted |

---

## ADR-0001: MongoDB as the database

**Status:** Accepted. Proposed on 2025-10-20 as ADR 01, in use since the MongoDB integration on 2025-11-10.

**Context.** The app has to store users and their libraries. A library holds titles from five external APIs, and each API returns different fields for a title. The original record weighed the candidates on features, integration effort and extensibility, and left the decision open.

**Decision.** MongoDB 7, accessed through Spring Data MongoDB. A library entry stores a snapshot of the title (`mediaType`, `externalId`, `title`, `imageUrl`, `sourceUrl`) next to the user's `status`, `rating` and `notes`, plus a free-form `meta` map for fields only one source knows. A unique compound index on `userId`, `mediaType` and `externalId` allows one entry per user and title.

**Consequences.** A new source-specific field needs no schema migration, it lands in `meta`. The snapshot keeps an entry readable when the source changes or drops the title, and it lets the stored title go stale. The integration tests run against an embedded MongoDB, so CI needs no database service. The database enforces no relations: the backend links entries and users through `ObjectId` fields itself. The move from IMDb to TMDB ids (#14) has to rewrite `externalId` in existing entries on its own.

---

## ADR-0002: One search provider per media type

**Status:** Accepted (November 2025).

**Context.** The app searches anime, manga, movies, series, games, books and music. Each source has its own API, response format and limits, and the team expected sources to change. The planned move from IMDb to TMDB (#13) is the first such change.

**Decision.** A `SearchProvider` interface with `getType()` and `search(query, limit)`. Each media type gets one Spring bean that calls its client and maps the response to the shared `SearchResult` DTO. `SearchServiceImpl` receives every provider as a list, filters by the requested types and removes duplicates by `type#id`. Each provider carries `@ConditionalOnProperty` on `search.<type>.enabled`, so `application.yml` can switch a source off.

**Consequences.** A new media type means a new provider and a client, and the service and controller stay untouched. Movies and series share one client and stay two providers. The service calls the enabled providers one after another with blocking requests, so a search without a type filter takes as long as all sources together. Caching the client responses (#5) shortens repeated searches.

---

## ADR-0003: JWT in HttpOnly cookies with refresh token rotation

**Status:** Accepted. The tokens moved into cookies on 2025-12-14, the rotation followed on 2026-01-23.

**Context.** The first login returned the JWT in the response body, so the frontend kept it where JavaScript could read it, and an injected script could read it too. The access token needed a short lifetime without logging users out every few minutes.

**Decision.** The backend signs an access token (15 minutes) and a refresh token (14 days) with HMAC-256 and sets both as cookies with `HttpOnly`, `SameSite=Lax` and path `/`. `JwtFilter` reads the access token from its cookie on every request. `/auth/refresh` issues a new pair. `RefreshTokenService` stores one refresh token per user in MongoDB and deletes the previous one whenever it creates a new one. In the frontend, `fetchWithRefresh` retries a request once after a 401 and a successful refresh.

**Consequences.** Frontend code never touches a token. A stolen refresh token stops working once the rightful user refreshes. Storing one token per user also means a login on a second device ends the session on the first. The cookies carry `Secure=false` so they work over plain HTTP on localhost, and a deployment behind HTTPS has to turn that on. The CORS configuration allows `http://localhost:5173` only.

---

## ADR-0004: Package by feature in the backend

**Status:** Accepted (January 2026).

**Context.** The backend started with packages per technical layer. Search, auth, user and library code sat spread across controller, service and repository packages, so a change to one feature touched several of them. `UserService` also carried the authentication logic.

**Decision.** Each feature owns a package under `app.mediatracker.feature`: `auth`, `user`, `library` and `search`, each with the sub-packages it needs, such as `controller`, `service`, `repo`, `model` and `dto`. Cross-cutting setup stays in `config`, `security` and `exception`. `AuthService` took the authentication logic out of `UserService`.

**Consequences.** A change to one feature stays inside one directory tree, and a new feature starts as a new package. Features still reach into each other where the domain asks for it: `auth` reads users through the `user` repository, and `config.DataSeeder` builds users and library entries.

---

## ADR-0005: Git flow with `develop` and issue branches

**Status:** Accepted (September 2026, #9). The merge method changed to squash with #70.

**Context.** Five people committed to the project in its first months, first on HdM GitLab. Commits used types such as `add:` and `update:` without an issue link, branch names followed no scheme, and branches reached `develop` as squash and as merge commits. After the move to GitHub (#1) the history no longer showed which change belonged to which requirement.

**Decision.** `develop` is the default and integration branch. Every change starts with an issue and a `type/short-description-#issue` branch off `develop`. Commits follow `<type>: <description> #<issue>`, and so does the pull request title. Pull requests into `develop` get squashed, so `develop` holds one commit per change, titled like `fix: clear the four ESLint warnings in the frontend #55 (#69)`. `main` receives release merges from `develop` as merge commits with a SemVer tag, so both branches keep a shared history. Two rulesets protect the branches: changes arrive through pull requests, and the CI jobs and the Commit Check have to pass. The branch and commit rules follow the sister project OccuPi, and `CONTRIBUTING.md` holds the short form.

**Consequences.** Each commit on `develop` links to an issue and to its pull request, and the squash message lists the branch commits. The Commit Check rejects a malformed message before review. Commits from before the rule keep their format, the check starts after `a7ae511`. Nobody pushes to `main` or `develop` directly any more, the repository owner included.
