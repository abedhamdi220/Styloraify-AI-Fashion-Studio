# Styloraify Operations Guide

## 1. Requirements

The system consists of three services that must run within a trusted network. The Laravel server needs PHP, Composer, and a database compatible with the settings in `backend-laravel/.env`; the frontend needs Node.js and npm; and the image service needs Python and a separate virtual environment. Do not use the SQLite database bundled in the archive as a development or production database; it is a locally generated state, and the migrations and seeders remain the authoritative source of the schema.

| Service | Runtime requirements | Dependency file |
|---|---|---|
| Laravel | PHP compatible with [`composer.json`](../backend-laravel/composer.json), Composer, and a database | `backend-laravel/composer.lock` |
| React | Node.js and npm | `frontend/package-lock.json` |
| FastAPI | Python 3 and a virtual environment | `backend-laravel/image-ai-service/requirements.txt` |
| Image provider | The generation provider package/service and its credentials | The `emergentintegrations` contract used in `image_generator.py` |

## 2. Environment Setup

Create a separate environment file for each service, and do not use a shared file or place credentials inside the frontend. The following values illustrate the operational contract; they are not production-ready values.

| Service | Variable | Description |
|---|---|---|
| Laravel | `APP_ENV`, `APP_KEY`, and `APP_URL` | Application settings, the encryption key, and its public address. |
| Laravel | `DB_*` | The connection to the chosen database. |
| Laravel | `AI_SERVICE_URL` | The internal FastAPI address; see `config/services.php`. |
| Laravel | `INTERNAL_SERVICE_KEY` | A secret value that matches the image service to protect generation requests. |
| React | `REACT_APP_BACKEND_URL` | The Laravel origin in the frontend environment. |
| React | `REACT_APP_API_URL` | The API origin when called from client modules. |
| React | `REACT_APP_GOOGLE_CLIENT_ID` | The public Google OAuth client ID, with the authorized origins configured. |
| FastAPI | `INTERNAL_SERVICE_KEY` | The same secret present in Laravel when internal verification is enabled. |
| FastAPI | `ALLOWED_ORIGINS` | A comma-separated list of origins; restrict it to the production frontend. |
| FastAPI | Image provider credentials | The provider key/configuration in the service environment only. |

> **Security rule:** `REACT_APP_*` variables are embedded in the bundle and can be read from the browser. Never put API keys, passwords, or secrets inside them.

## 3. Running in Development

Carry out the steps inside each dedicated directory. Use a separate window or service for each process; do not start the image server from the React process or from an arbitrary web worker. Before the first backend run, review the database settings, run the migrations, and create sample data restricted to the local environment only.

| Component | Suggested sequence |
|---|---|
| Laravel | Install the Composer dependencies according to the lockfile, copy the environment template in a local environment, set `APP_KEY` and the DB, run the migrations/seeders, then start Laravel. |
| React | Inside `frontend/`, run `npm install`, set the `REACT_APP_*` variables, then use `npm start`. |
| FastAPI | Create a virtual environment, install the requirements, provide the approved image provider package, then run Uvicorn on a local or private network. |

Real generation does not run to completion until the `emergentintegrations` package or its compatible alternative and the image provider's credentials are available. Do not get around this limitation by disabling internal verification or by placing a provider key inside the code.

## 4. Building the Frontend and Deploying

`npm run build` inside `frontend/` produces a `build/` folder for static deployment. Do not commit it to Git; it is a rebuildable output and is excluded in the Git rules. Deploy it to a CDN or a static server, and set the environment variables before the build process; Create React App reads them at build time, not afterward, by default.

| Deployment environment | Necessary action |
|---|---|
| Development | Allow React on localhost to connect to the local Laravel address, with FastAPI inside the development network. |
| Testing | Use a separate database, OAuth keys, and image provider, and enable diagnostic logs without real user data. |
| Production | HTTPS, a reverse proxy, restricted CORS, FastAPI not directly exposed to the public, and credentials managed through a secrets service. |

## 5. FastAPI and the Image Service

The service runs a health endpoint and a generation endpoint. The request passes from Laravel to the service with an internal secret when enabled. Do not allow the public client to call the generation endpoint directly in production, because Laravel is the appropriate place to apply the quota and authentication and to tie the design to the user.

| Operational item | Recommendation |
|---|---|
| Port | Use the reference port 8002 inside a private network or expose it through a proxy. |
| CORS | Specify explicit origins; do not use a wildcard with cookies or credentials. |
| Image size | Apply limits in the proxy, Laravel, and FastAPI on the Base64 payload to avoid exhausting memory. |
| Timeouts | Set a reasonable timeout in Laravel when connecting to the service, and log provider failures without exposing the prompt or the token. |
| Storage | Use monitored storage for the resulting images instead of keeping large Base64 data in every record if usage grows. |

## 6. Recovery and Backup

Backing up the database, the resulting media files, and the secret configuration records is an operational responsibility separate from Git. Test restoration periodically in a separate environment. The recovery plan must include the lockfiles, the deployment files, and a copy of the migrations, in addition to the production database data and the media that should not be kept inside the repository.

| Asset | Protection method |
|---|---|
| Database | An encrypted, dated backup and a periodic restore test. |
| OAuth and image provider secrets | A secrets manager with rotation and the principle of least privilege. |
| Design media | Separate storage with an access, retention, and backup policy. |
| lockfiles | Kept in Git to ensure consistent rebuilds. |
| Error logs | Central aggregation with tokens, image content, and personal data sanitized. |

## 7. Pre-Production Checks

Before launch, verify that CORS is restricted, the admin permissions, user isolation when reading designs and orders, and that quota deduction/restoration works correctly. Run a documented test that goes from the frontend through Laravel to FastAPI using a test account and a test provider key. Verify a safe failure when `INTERNAL_SERVICE_KEY`, the provider key, or the Google client configuration is missing, and do not turn these errors into a silent success.

See [`VERIFICATION.md`](VERIFICATION.md) for the status of the tests that were performed on this version and their actual limits.
