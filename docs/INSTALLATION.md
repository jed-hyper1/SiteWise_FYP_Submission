# Installation

## Prerequisites

- Python 3.11+ (verified with 3.13)
- PostgreSQL 18.4 with PostGIS 3.6, pgRouting 4.0, pgcrypto, hstore, fuzzystrmatch
- Dart SDK 3.12+ and Flutter
- Node.js (the launcher runs two config generators)
- Supabase project for authentication (external identity provider)

## Backend

```sh
python -m venv .venv
.venv/Scripts/pip install -e "backend[dev]"
cp backend/.env.example backend/.env
# Fill in DATABASE_URL and Supabase values; never commit backend/.env.
```

## Database

See `docs/DATABASE_SETUP.md`. Apply `backend/baseline/*.sql` in filename order to an EMPTY database, then load `data/spatial/install_reduced_spatial.sql`.

## Web

```sh
cd fyp_jaspr_web
dart pub get
dart run jaspr_cli:jaspr build
```

The launcher requires `fyp_jaspr_web/build/jaspr/index.html`; build it before starting the server. Auth configuration is generated from `backend/.env` by `fyp_jaspr_web/tool/gen_auth_config.js`.

## Mobile

```sh
flutter pub get
node fyp_mobile_app/tool/ensure_sitewise_dev_config.js
flutter run
```

The generated `fyp_mobile_app/assets/config/sitewise_dev.json` is declared in `pubspec.yaml` and must exist before a Flutter build.

## Start

From the repository root, run `run-sitewise.ps1` on port 8090. `GET http://localhost:8090/health` should return `ok`.
