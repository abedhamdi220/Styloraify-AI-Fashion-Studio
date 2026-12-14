# Styloraify Architecture

## 1. Core Components

Styloraify relies on a clear separation between the interface, the business logic, and image processing. The React frontend presents the design and administration journeys, Laravel handles authentication, data persistence, and business decisions, while FastAPI processes the heavy image requests and communicates with the generation provider. This separation keeps generation keys and image processing out of the browser, and lets the image service scale independently of the users' API.

| Component | Path | Technology | Responsibility |
|---|---|---|---|
| Client and admin application | [`frontend/`](../frontend/) | React, CRACO, Tailwind, Radix | Landing pages, dashboard, design, orders, administration, and notifications. |
| Business API | [`backend-laravel/`](../backend-laravel/) | Laravel | JWT, users, designs, orders, coupons, showcase designs, and notifications. |
| Image engine | [`backend-laravel/image-ai-service/`](../backend-laravel/image-ai-service/) | FastAPI, Pillow, NumPy | Image generation, compositing the logo and the personal photo, and Base64 conversion. |
| Storage | migrations in [`backend-laravel/database/`](../backend-laravel/database/) | The database chosen by Laravel | The user, design, order, coupon, usage, notification, and showcase design entities. |

## 2. The Design Creation Flow

Laravel validates the design inputs and the user's quota before calling the internal service. In production, the browser should not connect to the FastAPI service directly; the request passes through Laravel so that control over identity, quota, logging, and secrets management stays on the server.

```mermaid
sequenceDiagram
    participant U as User
    participant F as React
    participant L as Laravel
    participant P as FastAPI Image Service
    participant G as Image generation provider
    participant DB as Database

    U->>F: Selects the garment, description, color, and angle
    F->>L: Preview/create request with the user token
    L->>L: Form Request validation and design quota check
    L->>P: POST /generate with X-Internal-Key
    P->>G: Image generation request
    G-->>P: Generated image
    P->>P: Composites the logo/personal photo if present
    P-->>L: Base64 + application statuses and warnings
    L->>DB: Saves the design or its metadata
    L-->>F: Design result
    F-->>U: Shows the result and save/order options
```

| Stage | File/layer | Controls |
|---|---|---|
| Validation | `PreviewDesignRequest` and `SaveDesignRequest` | Separates validation from the controller and sets limits on inputs before processing. |
| Authorization | `DesignController` and `DesignPolicy` | Restricts design operations to the user or the appropriate permission. |
| Internal call | `DesignService` | Uses `AI_SERVICE_URL` and `INTERNAL_SERVICE_KEY` to connect to the internal service. |
| Processing | `image_generator.py` | Decodes Base64, processes the logo and the photo, and returns separate success/warning fields. |
| Persistence | `Design` and `DesignResource` | Stores/exposes the data the frontend needs after the operation completes. |

## 3. The Image Service

The FastAPI service exposes a health endpoint and a generation endpoint. The request structure accepts the description, the garment, the color, and the viewing angle type, in addition to an optional logo and an optional user photo in Base64 format. The service returns indicators that are independent of whether the logo or the user photo was applied successfully, so that the frontend does not assume that any optional processing succeeded merely because the base image was created successfully.

| Capability | Behavior |
|---|---|
| Logo enhancement | Removing a flat background, trimming transparent edges, proportional scaling, and a slight distortion that matches the garment's curvature. |
| Lighting blending | Using the fabric area under the logo for visual blending instead of pasting a flat logo without context. |
| User photo | Accepts an optional photo from the frontend within the request contract to handle the personal preview scenario. |
| Protection | An optional check of `X-Internal-Key` when `INTERNAL_SERVICE_KEY` is set. |
| CORS | The `ALLOWED_ORIGINS` value determines the allowed origins; do not use `*` with credentials in production. |

> **Integration limits:** The service calls a provider from `emergentintegrations` inside the generation endpoint. This provider is not part of the bundled code, so the deployment team must supply it from its approved source before enabling actual generation.

## 4. The API and Business Functions

The API is divided into user routes and admin routes. The current version adds Form Requests and API Resources to reduce repeated validation and standardize the response shape, and also adds events and listeners to connect important changes to notifications and the operational log.

| Area | Implementation points | Result |
|---|---|---|
| User and identity | `AuthController`, `OAuthController`, and `Auth/*` requests | Registration, account creation, and optional Google OAuth integration. |
| Designs | `DesignController`, `DesignService`, and `Designs/*` requests | Previewing, saving, and managing design preferences. |
| Orders and coupons | `OrderController`, `CouponController`, and `CreateOrderRequest` | Creating an order, validating the coupon, and recording usage. |
| Showcase designs | `ShowcaseController` and `ShowcaseDesign` | Displaying and selecting promotional designs. |
| Administration | `Admin/*` controllers and `Admin/*` requests | Managing users, quotas, orders, designs, and coupons. |
| Notifications | `NotificationController`, events, and listeners | Creating, displaying, and managing notifications tied to login, design, order, and coupon. |

## 5. The Frontend

The frontend uses React Router to divide the public routes, the user panel, and the admin panel. This version adds the [`GoogleLoginButton`](../frontend/src/components/GoogleLoginButton.jsx), which relies on `@react-oauth/google`, so running it requires setting `REACT_APP_GOOGLE_CLIENT_ID` and accepting the correct redirect domains in the Google Cloud configuration. The frontend uses `REACT_APP_BACKEND_URL` and `REACT_APP_API_URL` instead of hardcoded addresses, which allows the development, test, and production environments to be separated.

| Page | Responsibility |
|---|---|
| `LandingPage` | Introducing the platform and the login/registration path. |
| `Dashboard` | Choosing the garment, configuring the design, uploading the logo or photo, displaying the result, and managing designs and orders. |
| `AdminDashboard` | Statistics and management of users, orders, designs, coupons, and showcase designs. |
| `ShowcaseManager` | Managing the visual content dedicated to display. |

## 6. Maintenance Rules

When adding a new endpoint, add a Form Request and a Resource when needed, and define the access policy before writing the business logic. Do not pass large Base64 payloads without limits, and do not move the token or the image provider key into React. When changing the `/generate` contract, update `ImageRequest` in FastAPI, `DesignService`, and the Dashboard interface together, then add an acceptance test for the full flow in an environment where provisioned test data is available.
