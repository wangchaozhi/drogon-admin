<div align="center">

<img src="front/public/favicon.svg" width="96" height="96" alt="drogon-admin Logo" />

# drogon-admin

**A C++20 coroutine admin platform built with Drogon, React 19, and Ant Design 6 — featuring RBAC, audit logs, and Argon2id authentication.**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/drogon-admin?color=007aff&label=Release)](https://github.com/wangchaozhi/drogon-admin/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/drogon-admin?style=flat&color=f59e0b)](https://github.com/wangchaozhi/drogon-admin/stargazers)
[![backend](https://github.com/wangchaozhi/drogon-admin/actions/workflows/backend.yml/badge.svg)](https://github.com/wangchaozhi/drogon-admin/actions/workflows/backend.yml)
[![frontend](https://github.com/wangchaozhi/drogon-admin/actions/workflows/frontend.yml/badge.svg)](https://github.com/wangchaozhi/drogon-admin/actions/workflows/frontend.yml)

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

[Download Latest](https://github.com/wangchaozhi/drogon-admin/releases/latest)

</div>

---

A modular C++ web service skeleton based on **Drogon** paired with a **React 19 + Ant Design 6** frontend, built with Windows + MSVC + vcpkg (as well as Linux/macOS/Alpine musl). Powered end-to-end by **C++20 coroutines** (`drogon::Task` / `AsyncTask` / `co_await execSqlCoro`) with zero synchronous SQL blocking the event loop.

## Screenshots

Screenshots from the [project introduction on Zhihu](https://zhuanlan.zhihu.com/p/2096936958840804441).

**System Dashboard**

![System Dashboard](docs/images/zhihu/2096936958840804441-01.jpg)

**User Management**

![User Management](docs/images/zhihu/2096936958840804441-02.jpg)

**Audit Logs**

![Audit Logs](docs/images/zhihu/2096936958840804441-03.jpg)

## Directory Structure

```text
drogon-admin/
├── src/                        # C++ backend source
│   ├── main.cc                 # Thin entry point
│   ├── core/                   # Framework layer: Bootstrap / Result / Logger
│   ├── common/                 # Utilities: TimeUtil / CryptoUtil / JwtUtil
│   ├── filters/                # Cross-cutting filters: AuthFilter / CorsFilter / PermissionFilter / PermissionRegistry
│   ├── plugins/                # Global singletons: ConfigPlugin
│   └── modules/                # Autonomous business modules
│       ├── user/
│       │   ├── UserController  # HTTP routes (AsyncTask coroutines)
│       │   ├── UserService     # Business orchestration (drogon::Task)
│       │   ├── UserRepository  # Data access (co_await execSqlCoro)
│       │   └── dto/            # Request / response DTOs (LoginReq / CreateUserReq ...)
│       ├── rbac/
│       │   ├── RoleController      # Role management (AsyncTask)
│       │   ├── MenuController      # Menu management (AsyncTask)
│       │   ├── PermissionController# Permission listing (AsyncTask)
│       │   ├── RbacService         # RBAC business logic + caching (coroutines)
│       │   ├── RbacRepository      # RBAC data access (coroutines)
│       │   └── dto/                # RBAC DTOs
│       ├── audit/              # Audit log Controller / Repository / DTO
│       └── dashboard/          # Admin system overview statistics
├── front/                      # Frontend (React 19 + Vite + Ant Design 6 + React Router)
│   └── src/
│       ├── pages/              # Pages: login / dashboard / profile / admin (users/roles/menus/audit) / error
│       ├── layouts/            # AdminLayout (sidebar + header)
│       ├── routes/             # Permission-aware nested routes (ProtectedRoute)
│       ├── components/         # AppHeader / DynamicMenu / HasPerm
│       ├── api/                # Modular API clients (auth / user / role / menu / permission)
│       ├── context/            # AuthContext
│       ├── hooks/              # useAuth / useDevice (responsive desktop/tablet/mobile)
│       ├── theme/              # Ant Design theme customization
│       └── utils/              # Utilities such as remember-me
├── config/config.json          # Drogon runtime config (DB, environment, registration mode)
├── docker/Dockerfile.musl      # Static musl build + non-root runtime image
├── compose.yml                 # Hardened local deployment with persistent volumes
├── sql/
│   ├── schema.sql              # Current full baseline (fresh installs)
│   └── migrations/             # Filename-ordered versioned incremental migrations
├── data/                       # SQLite database directory (created automatically at runtime)
├── build.bat / build_vs.bat    # Windows build scripts
├── CMakeLists.txt
└── vcpkg.json
```

## Prerequisites

### Backend
1. Visual Studio 2022 (with Desktop development with C++ workload supporting C++20 coroutines)
2. CMake 3.20+
3. [vcpkg](https://github.com/microsoft/vcpkg) with the `VCPKG_ROOT` environment variable set
4. Drogon with the `sqlite3` feature enabled; dependencies: `drogon[sqlite3]`, `argon2`, `jsoncpp`, `openssl`, `zlib`, `sqlite3` (declared in `vcpkg.json` and fetched automatically on first build)
5. Python 3.10+ (for cross-platform API integration tests; pass `-DBUILD_TESTING=OFF` for build-only)

### Frontend
1. Node.js 26+
2. npm 10+

## Backend Build & Run

In **x64 Native Tools Command Prompt for VS 2022**:

```bat
REM Option A: Run directly (defaults VCPKG_ROOT = E:\dev\vcpkg)
build.bat

REM Option B: Explicitly specify another vcpkg path
set VCPKG_ROOT=C:\path\to\vcpkg
build.bat

REM Option C: Use the Visual Studio generator
build_vs.bat
```

Output binary: `build\Release\drogon-admin.exe`, with `config\` copied alongside automatically.

> On Windows, the `x64-windows-static-md` triplet is used: third-party vcpkg dependencies (Drogon, OpenSSL, jsoncpp, zlib, sqlite3, etc.) are statically linked into `drogon-admin.exe`, while the CRT remains dynamic (`/MD`). The resulting executable runs directly on Windows 10/11 machines with the VC++ Runtime installed without bundling a pile of DLLs.

Run:

```bat
cd build\Release
drogon-admin.exe
```

In development mode, if no JWT secret is provided, an ephemeral random secret is generated and existing tokens become invalid upon restart. In production, you must explicitly supply a secret of at least 32 characters or the server refuses to start:

```bat
set DROGON_ENV=production
set DROGON_JWT_SECRET=<random-secret-at-least-32-chars>
drogon-admin.exe
```

For production deployments, it is recommended to store the secret in a dedicated file and pass only its path so the secret never appears in container configs, process environments, or diagnostics:

```bash
export DROGON_ENV=production
export DROGON_JWT_SECRET_FILE=/run/secrets/drogon_jwt_secret
./drogon-admin
```

`DROGON_JWT_SECRET` and `DROGON_JWT_SECRET_FILE` are mutually exclusive; setting both causes startup to fail. The secret file must be a readable regular file, at most 4096 bytes, containing a single line (a trailing newline from secret generators is safely stripped). Application logs record only the secret source, never the path or content.

`DROGON_REGISTRATION_MODE` supports `first-user` (default: only the first user registers as admin), `open` (open registration; subsequent users receive the regular `user` role), and `disabled` (disables public registration). Passwords are hashed with randomly salted Argon2id; legacy SHA-256 hashes are automatically upgraded upon successful login.

By default, 5 consecutive failed logins lock the account for 15 minutes, configurable via `DROGON_LOGIN_MAX_FAILURES` (3–20) and `DROGON_LOGIN_LOCK_SECONDS` (30–86400). JWTs embed a session version; non-existent emails still run an equal-cost dummy Argon2id verification and return the same response as a wrong password, mitigating timing-based account enumeration.

Before password verification, the app enforces an in-process login rate budget: by default 120 requests globally and 10 per normalized email every 60 seconds. Exceeding the limit returns HTTP 429, stable error code `4292`, and `Retry-After` to prevent random-email credential stuffing from exhausting Argon2id CPU/memory. Identifiers are stored only as SHA-256 fingerprints in a bounded in-memory table (never plaintext emails). Tune via `DROGON_LOGIN_RATE_LIMIT_GLOBAL` (10–100000), `DROGON_LOGIN_RATE_LIMIT_PER_IDENTIFIER` (3–global limit), and `DROGON_LOGIN_RATE_LIMIT_WINDOW_SECONDS` (1–3600). Because rate-limit state is in-process, multi-replica deployments should also add shared source rate limiting at the ingress gateway.

Changing a password immediately invalidates older tokens, and protected endpoints reject disabled or deleted accounts in real time. Users can change their own password in Profile after verifying their current password; on success, all active tokens across devices are revoked and re-login is required. Clicking "Log Out" in the header calls the server-side logout endpoint to bump the session version and actively revoke all issued tokens—even tokens copied to other devices stop working immediately.

Login emails are trimmed and lowercased, and a `COLLATE NOCASE` unique index prevents case-variant duplicate accounts. Admins can enable/disable accounts on the user edit page; changing email, password, status, or roles revokes that user's existing tokens. The User Management page also provides "Force Logout" to revoke all active tokens for a target account on demand and record an audit entry.

The last active administrator is protected inside a transaction—deleting, disabling, or stripping the admin role from the last admin is forbidden. The built-in `admin` role holds system-wide superuser privileges; built-in roles cannot be deleted and admin permission mappings cannot be manually altered.

Key write operations on users, roles, and menus as well as self-service password changes are recorded in an audit log that survives entity deletion, capturing actor, action type, target, request ID, timestamp, and whitelisted safe details. Audit writes use best-effort semantics: failures emit a prominent server warning without turning a succeeded business operation into a failure; passwords, password hashes, and tokens are never written to audit details.

Unexpected database or server exceptions return only generic errors to clients, while detailed causes and request IDs go exclusively to server logs to avoid leaking SQL or internal structure. User list pagination caps at 200 items per page and strictly rejects invalid page numbers, overly long keywords, and non-integer parameters. Auth and RBAC DTOs strictly validate JSON field types, lengths, ID counts, and identifier formats without allowing JsonCpp implicit string/number coercions.

### CORS & Production Boundaries

Cross-origin requests are disallowed by default (the dev server proxies `/api` through Vite). When deploying frontend and backend on different origins, configure a comma-separated whitelist of **exact origins**:

```bash
DROGON_CORS_ALLOWED_ORIGINS=https://admin.example.com,https://ops.example.com
DROGON_CORS_ALLOW_CREDENTIALS=false
DROGON_CORS_MAX_AGE_SECONDS=600
```

Wildcard `*` is forbidden in production; preflight allows only `GET/POST/PUT/DELETE/PATCH` and `Authorization/Content-Type/X-Request-ID`. All API responses (including auth failures and 404s) include CORS, CSP, Permissions Policy, and other security headers along with `Cache-Control: no-store` so browsers and proxies never cache account, permission, or session data on disk.

Terminate TLS at Nginx, Caddy, or a cloud load balancer and have Drogon listen only on an internal network. Enable `DROGON_ENABLE_HSTS=true` only after confirming all public traffic is HTTPS.

## Container Deployment

The production image uses a multi-stage Alpine build running a static musl executable as UID 10001 with a read-only root filesystem and zero Linux capabilities:

```bash
cp .env.example .env
mkdir -p secrets
openssl rand -hex 32 > secrets/jwt_secret
docker compose up -d --build
docker compose ps
curl http://127.0.0.1:8080/api/ready
```

Compose mounts `./secrets/jwt_secret` read-only at `/run/secrets/drogon_jwt_secret` without injecting the secret into environment variables. If the secret lives elsewhere, set `DROGON_JWT_SECRET_PATH` in `.env`; `secrets/` is ignored by both Git and the image build context. If the secret file is missing, empty, multi-line, or too long, the application fails fast before binding its port.

Compose binds to `127.0.0.1` by default and expects a local reverse proxy to serve public HTTPS. SQLite data, logs, and uploads live in named volumes—back them up before upgrading. Container health checks query `/api/ready`, while `/api/health` is reserved for process liveness.

### Graceful Shutdown & Traffic Draining

Upon receiving `SIGTERM` or `SIGINT`, the server immediately enters `draining` mode: `/api/ready` returns 503 and regular business endpoints return 503 with `Retry-After`, while `/api/health` and `/api/metrics` remain available for diagnostics. The process waits for in-flight requests to finish, then stops Drogon and flushes async console logs; if the deadline expires, it logs the remaining request count and forces exit. Sending a second shutdown signal skips waiting.

The default drain timeout is 10 seconds and can be tuned via `DROGON_SHUTDOWN_GRACE_SECONDS` (1–300); it must be shorter than the orchestrator's kill deadline. `compose.yml` sets a 15-second `stop_grace_period`, leaving 5 seconds of headroom for draining and log flushing. On Kubernetes, wire `/api/ready` to `readinessProbe`, `/api/health` to `livenessProbe`, and ensure `terminationGracePeriodSeconds` exceeds the app drain timeout.

### SQLite Online Backup & Restore Drills

Never copy a live `drogon-admin.db` directly: committed transactions may still reside in the WAL, leaving raw copies stale or corrupt. The bundled backup script uses the SQLite Online Backup API to produce a transactionally consistent snapshot while the service stays online, running `integrity_check` and `foreign_key_check` before atomic publication:

```bash
# Container deployment: retains the 14 most recent verified backups in ./backups
docker compose --profile ops run --rm backup

# Non-container deployment
python scripts/sqlite_backup.py backup \
  --source data/drogon-admin.db --output-dir backups --retain 14

# Re-verify file size, SHA-256, DB integrity, and foreign keys before restore drills
python scripts/sqlite_backup.py verify \
  --database backups/drogon-admin-<UTC-timestamp>.db
```

Each `.db` snapshot ships with a `.manifest.json` recording SHA-256, size, SQLite version, and migration baseline; failed temporary snapshots are never published or counted toward retention. On Linux, set `DROGON_BACKUP_UID=$(id -u)` and `DROGON_BACKUP_GID=$(id -g)` so container-created backups are owned by your operator user. Schedule the Compose command periodically and sync `backups/` off-host or to object storage.

To restore: run `verify` first, stop the backend, preserve the current data directory, remove stale `-wal`/`-shm` files, write the verified snapshot to a temporary file in the same data directory and atomically rename it to `drogon-admin.db` (preserving `10001:10001` ownership for containers). Start the service, confirm `/api/ready` returns 200, and run a login smoke test. Back up before every release and run quarterly restore drills in an isolated environment; never replace database files while the backend is running.

## Frontend Development & Build

```bat
cd front
npm install          REM First-time setup
npm run dev          REM Local dev server (default http://localhost:5173)
npm test             REM Vitest component & auth client tests
npm run build        REM Production build into front/dist
npm run preview      REM Preview production build
```

The frontend calls `http://127.0.0.1:8080/api/*` through modules under `src/api/`. After login, the JWT is stored locally and managed globally by `AuthContext`. `ProtectedRoute` enforces route-level auth and permissions, redirecting unauthorized requests to `/403`.

"Remember me" persists only the email address, never the password. Refocusing the window refreshes user roles and permissions; transient network errors keep the token and offer retry, and only an explicit 401 clears login state. All pages and admin layouts are route-level lazy-loaded into separate production chunks, and a root error boundary catches unhandled React render errors with a recoverable reload screen. Admins with `dashboard:stats` see user status, role, visible menu, and 24-hour audit statistics on the dashboard, while regular users see their own role, permission, and menu overview.

## Default API Endpoints

| Method | Path                               | Auth | Permission      | Description                         |
|--------|------------------------------------|------|-----------------|-------------------------------------|
| GET    | /api/health                        | No   | —               | Liveness health check               |
| GET    | /api/ready                         | No   | —               | DB / migration readiness check      |
| GET    | /api/metrics                       | No   | —               | Prometheus runtime metrics          |
| GET    | /api/dashboard/stats               | Yes  | dashboard:stats | Admin system overview statistics    |
| POST   | /api/auth/register                 | No   | —               | Register account per policy         |
| POST   | /api/auth/login                    | No   | —               | Log in and obtain JWT               |
| POST   | /api/auth/logout                   | Yes  | —               | Log out and revoke active tokens    |
| GET    | /api/users/me                      | Yes  | —               | Get current authenticated user      |
| PUT    | /api/users/me/password             | Yes  | —               | Change current user's password      |
| GET    | /api/users/{id}                    | Yes  | —               | Query user by ID                    |
| POST   | /api/users                         | Yes  | user:create     | Admin creates a user                |
| POST   | /api/users/{id}/revoke-sessions    | Yes  | user:update     | Force-logout target user            |
| POST   | /api/users/{id}/unlock             | Yes  | user:update     | Unlock target user's login lock     |
| GET    | /api/roles                         | Yes  | role:view       | List roles                          |
| POST   | /api/roles                         | Yes  | role:create     | Create role                         |
| PUT    | /api/roles/{id}                    | Yes  | role:update     | Update role                         |
| DELETE | /api/roles/{id}                    | Yes  | role:delete     | Delete role                         |
| GET    | /api/roles/{id}/permissions        | Yes  | role:assign     | Get role permissions                |
| PUT    | /api/roles/{id}/permissions        | Yes  | role:assign     | Assign role permissions             |
| GET    | /api/menus                         | Yes  | menu:view       | List menus                          |
| GET    | /api/menus/tree                    | Yes  | menu:view       | Get menu tree                       |
| POST   | /api/menus                         | Yes  | menu:create     | Create menu                         |
| PUT    | /api/menus/{id}                    | Yes  | menu:update     | Update menu                         |
| DELETE | /api/menus/{id}                    | Yes  | menu:delete     | Delete menu                         |
| GET    | /api/permissions                   | Yes  | —               | List permissions                    |
| GET    | /api/audit-logs                    | Yes  | audit:view      | Query paginated / filtered audits   |

Run integration tests:

```bash
ctest --test-dir build -C Release --output-on-failure
```

CTest launches a temporary Drogon instance with an isolated SQLite database to black-box test registration/login, token revocation on password/role changes, login lockouts and admin unlocks, last-admin and built-in role protection, audit authorization/recording/sensitive-data redaction, and CORS/security headers. A standalone backup regression suite covers WAL snapshots, integrity checks, tamper rejection, and retention policies without touching the dev database.

Manual `curl` examples:

```bash
curl http://127.0.0.1:8080/api/health

curl -X POST http://127.0.0.1:8080/api/auth/register \
     -H "Content-Type: application/json" \
     -d '{"name":"Tom","password":"Correct-Horse-2026!","email":"tom@example.com"}'

curl -X POST http://127.0.0.1:8080/api/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email":"tom@example.com","password":"Correct-Horse-2026!"}'

curl http://127.0.0.1:8080/api/users/me \
     -H "Authorization: Bearer <JWT>"
```

## Adding a New Business Module

1. Create a directory under `src/modules/`, e.g. `order/`
2. Implement the `Controller / Service / Repository / dto` quartet
3. **No CMake or `main.cc` edits needed**: `file(GLOB_RECURSE …)` picks up sources automatically and Drogon auto-registers routes

## Enabling Auth / CORS Filters

Attach filters directly to Controller routes:

```cpp
ADD_METHOD_TO(UserController::create, "/api/users",
              drogon::Post, "filters::AuthFilter");
```

Or configure global filters in `config.json`.

## End-to-End Coroutine Architecture

- **C++ Standard**: `CMAKE_CXX_STANDARD = 20` with Drogon coroutine support enabled.
- **Repository**: All methods return `drogon::Task<T>` and use `co_await db->execSqlCoro(...)`; Drogon executes SQL on the SQLite worker thread and resumes the coroutine.
- **Service**:
  - `UserService` / `RbacService` methods return `drogon::Task<T>` and chain repository calls with `co_await`.
  - `RbacService` uses a **double-checked short-lock** cache pattern: lock to check cache → return on hit; on miss, release lock before `co_await`, then re-lock to populate. Locks are never held across `co_await` to avoid cross-thread resume deadlocks.
  - Invalid credentials throw `LoginInvalidError`, translated to 401 by the Controller.
- **Controller**: Methods use `drogon::AsyncTask xxx(HttpRequestPtr req, std::function<void(const HttpResponsePtr&)> cb, ...)`. Drogon manages coroutine frame lifetimes; parameters are passed by value for safe `co_await`.
- **Filter**: `HttpFilter::doFilter` has a fixed `void` virtual signature and launches a **free-function coroutine** `loadAndContinue(...)` returning `AsyncTask` to load the RBAC view before invoking `fccb()`.
- **Anti-pattern Prohibited**: Never call `execSqlSync` inside an `execSqlAsync` callback—SQLite's single worker thread will deadlock itself. All runtime business paths use `co_await execSqlCoro`; synchronous SQL is used only during startup migrations before serving traffic.

## Logging & Observability

- Dual output: `trantor::AsyncFileLogger` writes rotating logs to `logs/drogon-admin.log`, while a custom `AsyncConsoleSink` flushes `stdout` on a background thread so Windows QuickEdit selection stalls never block HTTP threads.
- Every request accepts or generates an `X-Request-ID` (8–128 alphanumeric, `.`, `_`, `-` characters; invalid values are replaced) propagated across response headers, error logs, and audit entries.
- Access logs emit single-line JSON with `request_id`, method, matched route template, status code, duration in microseconds, and authenticated user ID (4xx = WARN, 5xx = ERROR). Unmatched routes are logged as `<unmatched>`; raw URLs, query strings, `Authorization`, cookies, and request bodies are never logged.
- Applied migrations are tracked in `schema_migrations` inside `BEGIN IMMEDIATE` transactions with normalized-newline SHA-256 checksums; modified or missing historical migrations fail startup to prevent silent drift.
- `/api/metrics` exposes Prometheus text metrics (build version, uptime, active requests, readiness/draining state, status-class counters, request latency histogram, and global/identifier login rate-limit counters) without user or path labels to avoid PII and high cardinality.
- Audit log queries require `audit:view` (granted only to `admin` by default) and support `page`, `page_size`, and exact filters for `action`, `actor_user_id`, `target_type`, `target_id`, and `request_id`.

## Automatic First-User Admin Promotion

- Default `registration_mode=first-user`: only the first registered user receives the `admin` role, after which public registration closes.
- The check and user+role creation execute in the same SQLite `IMMEDIATE` transaction to prevent race conditions from creating multiple initial admins.
- Set `open` to allow open registration; subsequent users receive only the regular `user` role.

## RBAC Design

- **User–Role–Permission** model: `users` ↔ `user_roles` ↔ `roles` ↔ `role_permissions` ↔ `permissions`
- **Menus as Permissions**: Each menu maps to permissions (`menu` for page access, `button` for actions) linked via `menu_id`
- **Menu Tree Integrity**: Parent existence is validated on create/update, self-references and cycles are forbidden, and menus with children must be emptied before deletion
- **PermissionFilter**: Controller methods register permission codes in `PermissionRegistry`, verified against the JWT user on each request
- **Frontend Permissions**: `DynamicMenu` renders the sidebar from the backend tree; `HasPerm` toggles button visibility; `ProtectedRoute` guards routes

## Database (SQLite)

- Defaults to SQLite at `data/drogon-admin.db` (auto-created on first run)
- Startup aligns `sql/schema.sql` and runs `sql/migrations/*.sql` in filename order, recording versions and checksums in `schema_migrations`
- Enforces WAL mode, `synchronous=NORMAL`, a 5-second busy timeout, and foreign keys at startup; `/api/ready` verifies these pragmas and returns 503 if any are missing
- Foreign keys enforce RBAC referential integrity: deleting a user cascades role mappings, while deleting a role requires clearing user mappings first
- Built-in seed roles: `admin` (all permissions) and `user` (dashboard + profile only)
- `audit_logs` is indexed by time, action, actor, and target without a user foreign key so accountability persists after account/role deletion
- Configure connection parameters in `config/config.json` (`connection_number: 1` is recommended for SQLite):
  ```json
  "db_clients": [{
      "name": "default",
      "rdbms": "sqlite3",
      "filename": "data/drogon-admin.db",
      "connection_number": 1
  }]
  ```
- Schema, migrations, and some Repository queries target SQLite; switching to MySQL/PostgreSQL requires adapting SQL dialect and migrations.

## Inspecting the Database

- Recommended GUI: **DB Browser for SQLite** (https://sqlitebrowser.org/)
- Or CLI: `sqlite3 data/drogon-admin.db "SELECT * FROM users;"`

## CI & Releases

- **Manual builds**: Pushes to `main` do not auto-trigger builds. Trigger `backend`, `frontend`, or `musl-release` manually via Actions → `Run workflow` (build-only, no tag or release).
- **PR quality gates**: Pull requests targeting `main` automatically run builds to verify changes.
- **Version governance**: Root `VERSION` is the single source of truth and must match CMake, vcpkg, and frontend package/lockfiles. Pre-check locally with `python scripts/verify_release_version.py --tag v0.1.1`.
- **Manual release**: Run the `release` workflow from `main` with a tag matching `VERSION`. The orchestrator validates versions, creates an annotated tag, and explicitly dispatches `backend`, `frontend`, and `musl-release` (since tags pushed by `GITHUB_TOKEN` do not trigger other workflows). Concurrent runs on the same tag are serialized; existing tags are rejected unless `redispatch_existing` is checked on a tag still pointing to current `main`.
- **Tag-triggered release**: Pushing a `v*` tag (e.g. `v0.1.0`, `v1.2.3-rc1`) builds and uploads all platform artifacts to the GitHub Release:
  - `drogon-admin-<tag>-windows-x64.zip`
  - `drogon-admin-<tag>-ubuntu22-x64.tar.gz`
  - `drogon-admin-<tag>-macos-arm64.tar.gz` (experimental)
  - `drogon-admin-<tag>-linux-musl-x64.tar.gz`
  - `drogon-admin-<tag>-linux-musl-arm64.tar.gz`
  - `drogon-admin-front-<tag>.zip`
  - Every archive includes a matching `.sha256` checksum file and is also retained as a workflow artifact.
  - Tags containing `-` (e.g. `v1.0.0-rc1`) are marked as pre-releases.

Local tag push also triggers releases:

```bash
python scripts/verify_release_version.py --tag v0.1.1
git tag v0.1.1
git push origin v0.1.1
```
