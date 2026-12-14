# Styloraify AI Fashion Studio

**Styloraify** is an Arabic-language AI fashion design platform. It lets users create designs for specific garments, customize the description, color, and viewing angle, include a logo or a user photo in the generation request, and then save or order the design and follow notifications. It also includes an admin panel for managing users, designs, orders, coupons, and showcase designs.

> **Status of this version:** The frontend, backend, and bundled image-service updates have been merged into the `main` branch. The production frontend build and the syntax check of the Python service passed. The Laravel tests and the AI provider integration remain unexecuted in the current review environment, because PHP/Composer and the operational credentials are unavailable; details are in [`docs/VERIFICATION.md`](docs/VERIFICATION.md).

| Layer | Path | Responsibility |
|---|---|---|
| User interface | [`frontend/`](frontend/) | A React application with CRACO, Tailwind, and Radix components, serving the user journey and the admin panel. |
| Laravel API | [`backend-laravel/`](backend-laravel/) | Authentication, designs, orders, coupons, showcase designs, notifications, and admin endpoints. |
| Image service | [`backend-laravel/image-ai-service/`](backend-laravel/image-ai-service/) | A FastAPI service that generates the image, composites the logo and the user photo, and returns the result Base64-encoded. |
| Data schema | [`backend-laravel/database/`](backend-laravel/database/) | Migrations and seeders for users, designs, orders, coupons, and notifications. |
| Documentation | [`docs/`](docs/) | Architecture, operations, verification, and the changelog for the current version. |

## Architecture and Data Flow

The React frontend talks to the Laravel API through `REACT_APP_*` variables. Laravel receives protected generation requests and delegates image creation to the internal FastAPI service through `AI_SERVICE_URL`. The image service uses the generation provider configured in the deployment environment, then merges the logo or the user photo when the data is available and valid, and returns the result to Laravel and then to the frontend. Integration keys stay on the server only and are not bundled into the React build.

```mermaid
flowchart LR
    U[User] --> F[React Frontend]
    F -->|JWT / API| L[Laravel API]
    L -->|POST /generate + internal key| P[FastAPI Image Service]
    P -->|Image request| A[Image generation provider]
    A --> P
    P -->|Base64 + logo/photo status| L
    L --> D[(Database)]
    L --> F
    M[Admin] --> F
    F -->|Admin API| L
```

| Functional area | Main components | Behavior |
|---|---|---|
| Authentication | `AuthController`, `OAuthController`, and `GoogleLoginButton` | Local registration and login and optional Google OAuth integration, with the session token stored in the frontend. |
| Design creation | `DesignController`, `DesignService`, and `image_generator.py` | Previewing/generating the design, validating inputs, and saving the resulting designs. |
| Image customization | `image_generator.py` | Removing the logo's background, fitting it to the garment's curvature and lighting, and compositing the user's photo when available. |
| Store and orders | `OrderController`, `CouponController`, and `ShowcaseController` | Creating an order, applying a coupon, tracking the order, and displaying selected designs. |
| Admin panel | `Admin/*` controllers and `AdminDashboard` | Statistics and management of orders, users, designs, coupons, and showcase designs. |
| Notifications | `NotificationController`, events, and listeners | Storing and displaying notifications tied to business and design events. |

## Getting Started Locally

The platform needs three independent processes: the Laravel server, the React frontend, and the FastAPI service. Use development accounts and values only, and do not commit any `.env` files, image provider keys, or Google OAuth keys to Git.

| Service | Directory | Usual action | Reference port |
|---|---|---|---|
| Laravel | `backend-laravel/` | Install Composer dependencies, create `.env`, configure the database, run the migrations, then start the application server. | 8000 |
| React | `frontend/` | `npm install` then `npm start` for development, or `npm run build` to produce a bundle. | 3000 by default |
| FastAPI | `backend-laravel/image-ai-service/` | Create a Python virtual environment, install `requirements.txt`, set the environment variables, then run Uvicorn. | 8002 |

### Core Environment Variables

| Area | Variable | Purpose |
|---|---|---|
| Frontend | `REACT_APP_BACKEND_URL` | The origin of the Laravel server used for API routes. |
| Frontend | `REACT_APP_API_URL` | The API address when used from frontend modules. |
| Frontend | `REACT_APP_GOOGLE_CLIENT_ID` | The public Google OAuth client ID; it is not a secret but it must match the deployment domains. |
| Laravel | `AI_SERVICE_URL` | The address of the internal FastAPI service; the default setting points to `http://127.0.0.1:8002`. |
| Laravel and the image service | `INTERNAL_SERVICE_KEY` | An optional shared secret that protects the connection from Laravel to the image service. |
| Image service | `ALLOWED_ORIGINS` | The allowed CORS origins; use specific domains in production. |
| Image provider | Generation provider credentials | Injected into the image service environment only, and not placed in React or the repository. |

> The image service imports a provider named `emergentintegrations` when it performs generation. The [`requirements.txt`](backend-laravel/image-ai-service/requirements.txt) file documents the public dependencies, but the deployment team must supply the compatible generation provider package/repository and its credentials before enabling the real endpoint.

## Current Verification

| Test | Status | Note |
|---|---|---|
| `npm run build` in `frontend/` | Passed | Produced a production bundle successfully after merging the frontend and the Google OAuth integration. |
| React test runner | Works, with no matching test files | The command was run with `--passWithNoTests` to confirm the runner setup without claiming any test coverage exists. |
| FastAPI syntax check | Passed | The syntax of `image_generator.py` was verified without running the server or connecting to an external provider. |
| Laravel/PHPUnit | Not executed | The Laravel files and tests are available, but PHP and Composer are not available in the review environment. |
| Real generation and Google OAuth | Not executed | They require secrets and verified domains/accounts in an isolated runtime environment. |

## Files Added in This Version

Controllers, Form Requests, API Resources, Laravel events and listeners, the image service, the design interface, the admin panel, and Google authentication were added or updated. Three Form Request file names that were not PSR-4 compliant were also fixed before the merge so that Laravel's autoloading works.

| Document | Content |
|---|---|
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Details of the layers, the generation and data flows, and the admin functions. |
| [`docs/OPERATIONS.md`](docs/OPERATIONS.md) | Setting up each service, backups, deployment, and incident response. |
| [`docs/VERIFICATION.md`](docs/VERIFICATION.md) | The actual verification results, what was not tested, and a pre-production acceptance checklist. |
| [`docs/CHANGELOG.md`](docs/CHANGELOG.md) | A summary of the files and features added in this version. |

## Security and Deployment

Keep secrets in a secrets manager or protected environment variables, and use HTTPS, restricted CORS, and correct Google OAuth domains in production. Keep the FastAPI service on a private network behind Laravel or a trusted reverse proxy, and enable an identical `INTERNAL_SERVICE_KEY` on both sides of the connection. The Git rules exclude environment files, local SQLite databases, build outputs, and temporary runtime artifacts.
