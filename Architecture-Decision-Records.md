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
| [0006](#adr-0006-anime-folds-into-series-with-enrichment) | Anime folds into series, with Jikan and AniList as enrichment | Proposed, airing times superseded by ADR-0007 |
| [0007](#adr-0007-terms-of-the-external-sources) | Terms of the external sources | Proposed |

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

---

## ADR-0006: Anime folds into series, with enrichment

**Status:** Proposed (#11, September 2026). The AniList part is superseded by ADR-0007. Amends ADR-0002: the one-provider-per-media-type rule still holds, but anime stops being a media type of its own in search.

**Context.** A search returned the same work twice, as `anime` from Jikan and as `series` from the movie and series source. The move to TMDB (#13) raised whether TMDB alone can carry anime. The spike in #11 compared TMDB with Jikan, MyAnimeList, Wikidata, AniList and `Fribb/anime-lists` on eleven titles of different shapes: long-running shows (One Piece, Naruto Shippuden), split cours (Attack on Titan, Bleach TYBW), OVAs (Fullmetal Alchemist: Brotherhood), a film series (Demon Slayer), a standalone film (Your Name.) and five sequels airing in summer 2026.

TMDB models anime the way a viewer counts seasons, finds titles by their romaji name, delivers German data and watch providers, and matched MyAnimeList's episode numbering on every checked episode. It lacks two things the planned features depend on: a per-episode canon signal for completion (#25), and a time of day for the release calendar (#37) — its `air_date` for an episode at 01:00 JST shows German users the wrong day. Jikan has `filler` and `recap` flags per episode but failed uncached requests for a whole afternoon during the spike. AniList gave exact per-episode airing timestamps and answered every request.

**Decision.** TMDB is the only source for anime in search, the library, seasons and episodes; an anime is a `series` or a `movie` like any other. The Jikan anime search provider is removed. Anime-specific data is added in the background from two sources, linked through an id mapping:

- `Fribb/anime-lists` maps TMDB shows, seasons and episode offsets to MyAnimeList and AniList ids. Its TMDB season values are largely copied from TheTVDB, so every mapping is checked against TMDB's episode counts; entries that fail are flagged for manual correction. Wikidata serves as a CC0 cross-check.
- Jikan supplies `filler` and `recap` flags. They are imported once per episode and stored, because they barely change after an episode airs.
- AniList supplies airing timestamps for the release calendar, stored in UTC and shown in the viewer's time zone.

Enrichment never sits on the request path: when Jikan or AniList is unreachable, search, library and seasons keep working and only the flags or air times go stale.

**Consequences.** Anime and series duplicates disappear by construction, which shrinks #16 to anime films versus movies. Completion (#25) gets a real canon signal and the release calendar (#37) real air times. The price is three extra dependencies with their own failure modes and terms: `Fribb/anime-lists` and its upstream declare no licence, and AniList's terms and JustWatch's attribution duty for watch providers are open — all three go into #10 before implementation starts. The mapping needs a maintenance path for the cases the sanity check flags, such as Attack on Titan's *The Final Chapters*, which TMDB keeps in Season 0 while the mapping points at season 4. TMDB's Season 0 mixes canon-relevant specials with recaps and shorts, so extras need classification rather than a blanket rule. Evidence: the result comment on #11.

---

## ADR-0007: Terms of the external sources

**Status:** Proposed (#10, September 2026). Supersedes the airing-time part of ADR-0006: AniList is not used.

**Context.** Media Tracker depends on six search APIs, two mapping datasets and several embedded services, and until #10 nobody had read their terms. The repository is public, and the audit assumed the app is publicly deployed, non-commercial and without ads. Every source was checked on 2026-09-14 against its own published terms for cost, commercial use, attribution, storage, images, rate limits, whether the source is authorised by the data owner, and the risk of losing access. The audit found two blockers beyond licensing: `api.imdbapi.dev`, the current film and series source, no longer resolves, so that search returns nothing; and AniList, named in ADR-0006 for airing times, prohibits use inside competing anime or manga list and tracker services, which Media Tracker is.

**Decision.**

| Source | Decision | Conditions |
|---|---|---|
| TMDB | Keep | TMDB logo plus the notice required by §3 of its API terms · data cached for at most six months, so library snapshots are refreshed (#109) · JustWatch credited wherever watch providers appear · key handled per #108 |
| `api.imdbapi.dev` | Drop | Replaced by TMDB in #13 |
| Jikan / MyAnimeList | Keep while the app is private, replace before a public deployment | Jikan scrapes MyAnimeList, whose terms forbid automated collection and reuse. Manga search and the broadcast slot move to the official MAL API with a Client ID (#113). Filler and recap flags have no official source; their import stays an accepted risk and is switched off for a public deployment |
| AniList | Drop | Its terms prohibit use in tracker services and data storage |
| RAWG | Keep | Credit RAWG with an active link on every page showing its data or images · 20,000 requests a month on the free plan, so caching is required |
| OpenLibrary | Keep | Metadata is CC0 · descriptive User-Agent with contact (#12) · 1 request per second, 3 when identified · terms re-read once its pages are reachable again |
| iTunes Search | Replace | Apple permits it for promoting store content only. MusicBrainz (core data CC0, rest CC BY-NC-SA 3.0) and the Cover Art Archive take over music (#112) |
| `Fribb/anime-lists` | Keep with attribution | No licence of its own; built from `anime-offline-database` (ODbL 1.0, attribution to the project and manami-project) and `Anime-Lists/anime-lists` (no licence). Used at runtime to build the app's own mapping, cross-checked against Wikidata; **never committed to this public repository** as a copy. The maintainers are asked to state a licence |
| Wikidata | Keep | CC0, no attribution · User-Agent with contact as the Wikimedia policy requires |
| Google Fonts | Drop | Loading it sends visitors' IP addresses to Google, which LG München I (3 O 17493/20) held unlawful without consent. The icon is served locally (#110) |
| Demo seed data | Development only | The seeder runs on every empty database today and hotlinks third-party artwork; it is switched to development only (#111) |

Airing times for the release calendar (#37) come from TMDB's per-episode `air_date`, which carries the Japanese broadcast date, combined with the start time and time zone of the MAL API's `broadcast` field. For HELL MODE season 2, TMDB's 19 September 2026 and MAL's Saturdays at 01:00 JST describe the same broadcast.

**Consequences.** Film and series search stays broken until #13 lands, which turns the migration into the most urgent issue. Every kept source now has a written attribution duty, collected in #15. Library entries from TMDB need a refresh job, a first departure from ADR-0001's store-once snapshot. The release calendar loses AniList's exact per-episode timestamps and reconstructs them from two sources, which breaks when a broadcast moves to a different time without TMDB or MAL updating. Completion tracking (#25) keeps its canon signal only while the app is private; a public deployment needs another source or manual curation. Music search changes source and needs the same re-keying as #14. Before any public deployment, #51 has to confirm #110, #111, #113 and the attribution in #15. Evidence: the result comment on #10.
