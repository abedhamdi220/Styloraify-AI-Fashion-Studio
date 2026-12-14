# Changelog for the Merged Version

## The Final Version Pushed to `main`

This version combines the frontend, backend, and bundled image-service updates with the base repository. The merge preserves the separation of Laravel, React, and FastAPI instead of copying files into a single unified root that cannot be run.

| Area | Change |
|---|---|
| Laravel API | Updated the user, admin, design, order, coupon, showcase, and OAuth controllers, along with updating `routes/api.php`. |
| Validation and responses | Added Form Requests and API Resources to standardize input rules and the structure of returned data. |
| Events and notifications | Added events and listeners for designs, orders, coupons, user changes, and order statuses. |
| Frontend | Updated `Dashboard`, `LandingPage`, `AdminDashboard`, the API client, the showcase manager, and the Ping test. |
| Google OAuth | Added the `GoogleLoginButton` component and added the `@react-oauth/google` dependency to the frontend manifest and lockfile. |
| Image service | Updated `image_generator.py` to support improved blending of the logo and the personal photo, viewing angles, and explicit status fields. |
| Database | Added `AdminSeeder` and updated `DatabaseSeeder`; the local SQLite snapshot was not added to Git. |
| Public HTML | Updated `frontend/public/index.html` with an Arabic title, a preloader, and the Styloraify identity. |
| Security | Cleaned up the `.gitignore` rules and protected environment files, build outputs, SQLite databases, and the Python cache. |
| Documentation | Replaced the temporary README and added the architecture, operations, and verification guides and the changelog. |

## Maintainability Fixes

Three Form Request files in the attachments carried names that did not match the declared classes or the standard file name. The file names were adjusted before the merge to conform to PSR-4, without changing the namespace or class name inside them.

| Attached name | Approved name |
|---|---|
| `UpdateOrderStatusRequest .php` | `UpdateOrderStatusRequest.php` |
| `UpdateUserLimitRequest.php.php` | `UpdateUserLimitRequest.php` |
| `Web/LoginRequest.php.php` | `Web/LoginRequest.php` |

## Intentional Limits

Actual image generation and actual Google OAuth were not executed, because that requires keys, domains, and test accounts that should not be committed to the repository. The outdated frontend packages were also not forcibly updated during this merge. [`VERIFICATION.md`](VERIFICATION.md) explains the acceptance tests required before any production deployment.
