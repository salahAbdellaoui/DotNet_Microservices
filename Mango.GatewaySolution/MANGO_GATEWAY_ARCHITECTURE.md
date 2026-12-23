# Mango API Gateway Architecture

## 1. Executive Summary

`Mango.GatewaySolution` is the API Gateway project for the Mango microservices solution. It is implemented as an ASP.NET Core 8 minimal host using **Ocelot 19.0.2** and exposes one public routing entry point for the Product, Coupon, Shopping Cart, and Order APIs.

The gateway solves a practical distributed-system problem: browser and MVC clients should not need to know the host, port, HTTPS configuration, or individual endpoint layout of every backend service. The gateway accepts requests at a common address and forwards each request to the configured downstream microservice.

The solution currently routes 16 upstream operations:

| Area | Development downstream | Main public operations |
|---|---|---|
| Product | `https://localhost:7000` | List, retrieve, create, update, and delete products |
| Coupon | `https://localhost:7001` | List, retrieve, lookup by code, create, update, and delete coupons |
| Shopping Cart | `https://localhost:7003` | Read cart, upsert cart, remove cart, apply coupon, and request cart email |
| Order | `https://localhost:7004` | Retrieve orders, retrieve an order, create an order, create/validate Stripe sessions, and update status |

In production, Ocelot replaces localhost destinations with Azure App Service hostnames. The production gateway address is configured as `https://mangogateway.azurewebsites.net`.

### Architectural importance

The gateway is an infrastructure-facing component, not a replacement for microservices or their business logic. It centralizes path mapping and selected JWT authentication policy while each downstream service continues to own its controller behavior, database access, authorization rules, and domain operations.

## 2. Business Objectives

| Business objective | How it is currently supported | Limitation |
|---|---|---|
| Centralized API access | One gateway address maps to several backend services | The route set is static and split across Development and Production JSON files |
| Reduced client-side complexity | Clients use gateway paths instead of service-specific hosts | Clients must still understand route names and methods |
| Centralized cross-cutting concerns | JWT validation is configured once for routes with `AuthenticationOptions` | CORS, rate limiting, tracing, and centralized health checks are not implemented |
| Improved security | Bearer-token validation and route-level authentication can block invalid requests | Gateway validation does not replace downstream `[Authorize]` or role checks |
| Maintainability | Routing changes can be made in Ocelot JSON | Route configuration is repetitive and is not generated from service metadata |
| Separation of responsibilities | Controllers remain in the owning microservices | Direct service-to-service HTTP calls and Azure message bus calls still exist alongside gateway routing |

## 3. Architectural Overview

```mermaid
flowchart LR
    subgraph Client[Client Layer]
        W[Mango.Web MVC application]
        A[External/API clients]
    end

    subgraph Gateway[Gateway Layer]
        G[Ocelot API Gateway
ASP.NET Core 8
Development or Production routes]
    end

    subgraph Services[Microservices Layer]
        AUTH[Auth API]
        PROD[Product API]
        COUP[Coupon API]
        CART[Shopping Cart API]
        ORDER[Order API]
        EMAIL[Email API]
        REWARD[Reward API]
    end

    subgraph Data[Data and External Services]
        DB1[(Product database)]
        DB2[(Coupon database)]
        DB3[(Cart database)]
        DB4[(Order database)]
        BUS[Azure Service Bus]
        STRIPE[Stripe]
    end

    W --> G
    A --> G
    G --> PROD
    G --> COUP
    G --> CART
    G --> ORDER

    AUTH -. issues JWT -.-> W
    PROD --> DB1
    COUP --> DB2
    CART --> DB3
    ORDER --> DB4

    CART -->|HTTP: Product/Coupon| PROD
    CART -->|HTTP: Product/Coupon| COUP
    ORDER -->|HTTP: Product| PROD
    CART -->|Publish message| BUS
    ORDER -->|Publish rewards event| BUS
    BUS --> EMAIL
    BUS --> REWARD
    COUP --> STRIPE
    ORDER --> STRIPE
```

The gateway does not currently route Auth, Email, or Reward APIs. Auth is a separate token issuer. Email and Reward are integration/worker-facing services reached primarily through messaging rather than Ocelot routes.

## 4. Gateway Responsibilities

### 4.1 Request Routing

**Meaning:** Match an HTTP method and upstream path to a downstream service path.

**Implementation:** Each object under `Routes` in [`ocelot.json`](ocelot.json) or [`ocelot.Production.json`](ocelot.Production.json) contains `UpstreamPathTemplate`, `DownstreamPathTemplate`, `DownstreamScheme`, `DownstreamHostAndPorts`, and `UpstreamHttpMethod`.

**Example:**

- Request: `GET /api/product`
- Ocelot upstream path: `/api/product`
- Development destination: `https://localhost:7000/api/product`
- Production destination: `https://mangoservicesproductapi.azurewebsites.net/api/product`

**Benefits:** Central path mapping and environment-specific destinations.

**Limitations:** Routes are manually maintained, have no in-code route abstraction, and do not provide discovery or dynamic load balancing.

### 4.2 Reverse Proxy

**Meaning:** Forward the matched request to the downstream host and return the downstream response.

**Implementation:** `builder.Services.AddOcelot(builder.Configuration)` registers Ocelot, and `app.UseOcelot().GetAwaiter().GetResult()` runs the Ocelot middleware pipeline. Ocelot handles scheme, host, port, path, and allowed method forwarding.

**Benefits:** Clients do not need direct knowledge of downstream addresses.

**Limitations:** Ocelot configuration uses fixed hosts rather than service discovery. No custom aggregation, response rewriting, or gateway-level response shaping is implemented.

### 4.3 Authentication

**Meaning:** Verify that a caller presents a valid JWT access token.

**Implementation:** [`WebApplicationBuilderExtensions.cs`](Extensions/WebApplicationBuilderExtensions.cs) registers a JWT bearer scheme named `Bearer`. The gateway reads `ApiSettings:Secret`, `ApiSettings:Issuer`, and `ApiSettings:Audience` from configuration and validates the signing key, issuer, and audience.

It does not enable authorization middleware such as `app.UseAuthorization()` explicitly. However, route-level Ocelot `AuthenticationOptions` invokes bearer authentication for configured routes. Routes such as public Product `GET` and public Product retrieval do not use `AuthenticationOptions`.

**Benefits:** Invalid or unsigned tokens can be rejected before forwarding to an authenticated route.

**Limitations:** Role checks are not configured in Ocelot; role enforcement belongs to downstream `[Authorize(Roles = "ADMIN")]` attributes. The gateway also validates only routes that include the Ocelot authentication setting, so gateway and controller policies must remain aligned manually.

### 4.4 Authorization

**Meaning:** Determine whether an authenticated identity may perform an operation.

**Implemented:**

- Downstream Product and Coupon mutations require the `ADMIN` role.
- Downstream Order operations require authentication and include role-aware logic for the Order API.
- Shopping Cart routes are authenticated at the gateway but do not have `[Authorize]` attributes on the inspected controller; verify the route policy and service defense-in-depth before production exposure.

**Recommended:** Add route-level role policies or claims checks only for gateway-wide policies that are truly consistent across routes. Keep domain- and resource-level authorization in the owning service.

### 4.5 JWT Token Validation

**Implementation:**

- Signing key validation: enabled.
- Signing algorithm: symmetric HMAC key from `ApiSettings:Secret`.
- Issuer validation: enabled.
- Issuer: `mango-auth-api`.
- Audience validation: enabled.
- Audience: `mango-client`.
- Lifetime validation: provided by the default JWT bearer validation behavior unless overridden.

The same issuer/audience model is consumed by downstream APIs. Do not store a real production secret in source control.

### 4.6 Request and Response Transformation

**Implemented:** Ocelot maps upstream paths to downstream paths and forwards HTTP methods. It also supports query-string mapping for the Order routes, for example `/api/order/GetOrders/{id}` to `/api/order/GetOrders?userId={id}`.

**Not implemented:** Custom header injection, payload transformation, response shaping, or aggregation.

### 4.7 Centralized CORS

**Status:** Not implemented in `Mango.GatewaySolution`. No `AddCors` or `UseCors` registration appears in gateway startup.

**Effect:** If a browser calls the gateway from an external origin, browser CORS behavior must be addressed explicitly in gateway or hosting configuration.

**Recommendation:** Use a restrictive allow-list of known front-end origins and allow only required methods and headers.

### 4.8 Rate Limiting and Throttling

**Status:** Not implemented. The gateway route JSON contains no `RateLimitOptions`, and the project has no ASP.NET Core rate limiter registration.

**Recommendation:** Add named policies and route-specific limits before public deployment. Protect authentication, checkout, and cart operations differently from read-only catalog operations.

### 4.9 Logging and Monitoring

**Implemented:** Standard ASP.NET Core logging is configured through `appsettings.json` and environment integration. Default logging is `Information`, with Microsoft ASP.NET Core logs set to `Warning`.

**Not implemented:** Structured request logging, correlation IDs, metrics, OpenTelemetry, distributed tracing, or gateway-specific telemetry.

### 4.10 Error Handling

**Implemented:** ASP.NET Core host defaults and Ocelot's own proxy/error behavior. Some downstream controllers catch exceptions and return `ResponseDto.IsSuccess = false` rather than HTTP error codes.

**Not implemented:** A gateway-specific exception middleware or custom problem-details response format.

### 4.11 Health Monitoring

**Not implemented:** No `/health` or Ocelot health-check configuration exists. The gateway does expose `GET /`, mapped to `"Hello World!"`, but this is a startup smoke-test endpoint rather than a health probe that verifies downstream dependencies.

### 4.12 API Versioning

**Status:** Not implemented. Routes use unversioned paths such as `/api/product` and `/api/order`.

**Recommendation:** Introduce versioning deliberately, for example `/api/v1/product`, after establishing compatibility rules. Use deprecation headers or a staged migration rather than changing existing routes silently.

## 5. Internal Project Structure

```text
Mango.GatewaySolution/
├── Program.cs
├── Mango.GatewaySolution.csproj
├── appsettings.json
├── appsettings.Development.json
├── ocelot.json
├── ocelot.Production.json
├── Properties/
│   ├── launchSettings.json
│   └── ServiceDependencies/
│       └── MangoGateway - Web Deploy/profile.arm.json
├── Extensions/
│   └── WebApplicationBuilderExtensions.cs
├── .config/
│   └── dotnet-tools.json
└── bin/ / obj/                         Generated build outputs
```

| Component | Responsibility | Essential/optional |
|---|---|---|
| [`Program.cs`](Program.cs) | Configures JWT authentication, selects environment routes, registers Ocelot, maps `/`, and starts the proxy pipeline | Essential |
| [`Mango.GatewaySolution.csproj`](Mango.GatewaySolution.csproj) | Targets .NET 8 and references JWT bearer, IdentityModel, and Ocelot packages | Essential |
| [`ocelot.json`](ocelot.json) | Development route table and `https://localhost:7777` base URL | Essential for Development |
| [`ocelot.Production.json`](ocelot.Production.json) | Production Azure downstream hosts and gateway base URL | Essential for Production |
| [`appsettings.json`](appsettings.json) | Logging and JWT issuer/audience/signing-key configuration | Essential |
| [`appsettings.Development.json`](appsettings.Development.json) | Development logging overrides; inherits base appsettings | Optional by environment |
| [`WebApplicationBuilderExtensions.cs`](Extensions/WebApplicationBuilderExtensions.cs) | Creates the shared JWT bearer authentication configuration | Essential |
| [`launchSettings.json`](Properties/launchSettings.json) | Local HTTPS/HTTP URLs and Development environment selection | Development tool support |
| [`profile.arm.json`](Properties/ServiceDependencies/MangoGateway%20-%20Web%20Deploy/profile.arm.json) | Azure App Service deployment template for Visual Studio Web Deploy | Deployment support |

Generated `bin/` and `obj/` directories should not be edited and should normally be excluded from source control.

## 6. Request Lifecycle

### 6.1 Gateway middleware pipeline

```mermaid
flowchart LR
    R[HTTP request] --> A[ASP.NET Core host middleware]
    A --> J[JWT bearer authentication for protected Ocelot routes]
    J --> O[Ocelot route matching]
    O --> P[Ocelot downstream request proxy]
    P --> D[Downstream microservice controller]
    D --> RB[Downstream response]
    RB --> PO[Ocelot reverse-proxy response]
    PO --> C[HTTP response to client]
```

The exact pipeline is determined by ASP.NET Core host defaults and Ocelot's middleware. This repository does not register custom CORS, authorization, rate-limit, health, tracing, or exception middleware in `Program.cs`.

### 6.2 Request sequence

```mermaid
sequenceDiagram
    actor Client
    participant Gateway as Mango.GatewaySolution
    participant Auth as JWT validation
    participant Ocelot as Ocelot route matcher
    participant Service as Downstream microservice
    participant DB as Service database

    Client->>Gateway: HTTP request with optional Bearer token
    Gateway->>Gateway: ASP.NET Core and Ocelot middleware processing
    Gateway->>Ocelot: Match method and upstream path
    alt Route has AuthenticationOptions
        Ocelot->>Auth: Authenticate Bearer scheme
        Auth-->>Ocelot: Validated or rejected
        opt Invalid token or missing token
            Ocelot-->>Client: 401 Unauthorized
        end
    else Public route
        Ocelot->>Ocelot: No gateway authentication requirement
    end
    Ocelot->>Service: HTTPS request with downstream path
    Service->>Service: Controller and service authorization checks
    Service->>DB: Read or mutate domain data
    DB-->>Service: Query or transaction result
    Service-->>Ocelot: HTTP response
    Ocelot-->>Gateway: Reverse-proxy response
    Gateway-->>Client: Final HTTP response
```

### Practical lifecycle example

For `GET https://localhost:7777/api/product/5`:

1. The client sends the request to the gateway.
2. Ocelot matches the upstream template `/api/product/{id}` and method `GET` or `DELETE`.
3. Because this route contains `AuthenticationOptions`, the JWT bearer handler validates the token.
4. Ocelot forwards to `https://localhost:7000/api/product/5`.
5. `ProductAPIController.Get(int id)` looks up product 5 and maps it to `ProductDto`.
6. The response returns through Ocelot to the client.

For `GET https://localhost:7777/api/product`, no gateway `AuthenticationOptions` is configured. The route is public at the gateway, and `ProductAPIController.Get()` has no `[Authorize]` attribute.

## 7. Security Architecture

### Authentication versus authorization

- **Authentication** answers: "Who is this caller?" The gateway verifies JWT signature, issuer, and audience for selected routes.
- **Authorization** answers: "May this caller do this?" Product and Coupon mutation role checks belong inside downstream controllers. Order action `[Authorize]` attributes also belong in the service.

### Gateway security responsibilities

- Configure the shared JWT bearer scheme.
- Validate issuer, audience, and signing key for protected routes.
- Match route policies with downstream policies.
- Terminate HTTPS at the public edge or forwarding proxy, with downstream HTTPS kept in Ocelot configuration.
- Apply future CORS, rate limiting, and security headers centrally.

### Microservice security responsibilities

- Preserve `[Authorize]` and role checks on controllers and actions.
- Validate resource ownership and business authorization.
- Do not assume the gateway is the only enforcement boundary.
- Protect direct service endpoints and internal network access; a service should not trust a caller merely because the request bypassed the gateway.

### HTTPS and TLS

Development launch settings expose HTTPS on `https://localhost:7777` and HTTP on `http://localhost:5213`. Ocelot routes use `https` downstream in both configurations.

The production ARM deployment template sets `httpsOnly: true` for the Azure App Service. Certificate and TLS termination details are managed by the hosting platform unless overridden.

### Configuration and secrets

The base `appsettings.json` contains an `ApiSettings.Secret` value. It appears to be a development/sample placeholder and must not be reused or committed as a production secret. Use environment variables or Azure Key Vault/App Service application settings to supply the same key names securely.

Never log JWT values or put secrets into Ocelot route JSON.

### Common gateway risks

- A weak or shared signing key allows token forgery.
- Exposing downstream APIs allows bypass of gateway policies.
- Missing route authentication can expose operations unintentionally.
- JWT configuration drift between services causes valid tokens to fail differently across services.
- Broad CORS origins weaken browser security.
- An overly permissive gateway becomes a data or authorization enforcement layer without defense in depth.

## 8. Configuration and Environment Management

### Development

`ASPNETCORE_ENVIRONMENT=Development` is set for the local HTTPS and HTTP launch profiles. [`Program.cs`](Program.cs) therefore loads [`ocelot.json`](ocelot.json), whose downstream destinations use `localhost` and fixed ports:

- Gateway HTTPS: port `7777`
- Product API: `7000`
- Coupon API: `7001`
- Shopping Cart API: `7003`
- Order API: `7004`

### Production

When the environment name is `Production`, [`ocelot.Production.json`](ocelot.Production.json) is loaded. It uses Azure App Service hostnames and does not include downstream ports.

### Base JWT configuration example

The configuration shape is:

```json
{
  "ApiSettings": {
    "Secret": "<environment-provided-secret>",
    "Issuer": "mango-auth-api",
    "Audience": "mango-client"
  }
}
```

The value in repository source should be treated as a placeholder. Configure production values through environment variables or secret storage with a key naming convention such as `ApiSettings__Secret`, `ApiSettings__Issuer`, and `ApiSettings__Audience`.

### Ocelot route example

```json
{
  "UpstreamPathTemplate": "/api/product",
  "UpstreamHttpMethod": [ "POST", "PUT" ],
  "DownstreamPathTemplate": "/api/product",
  "DownstreamScheme": "https",
  "DownstreamHostAndPorts": [
    { "Host": "localhost", "Port": 7000 }
  ],
  "AuthenticationOptions": {
    "AuthenticationProviderKey": "Bearer"
  }
}
```

This is a real route pattern found in [`ocelot.json`](ocelot.json). The illustrative JSON above is for understanding route structure, not a new implementation.

## 9. Communication Between Microservices

### Gateway-to-service communication

- Protocol: synchronous HTTP/HTTPS through Ocelot.
- Mechanism: fixed downstream host/port or fixed Azure App Service hostname.
- Service discovery: not implemented.
- Load balancing: Azure/App Service or external infrastructure only; Ocelot has no repository-configured load-balancer policy.
- Timeouts, retries, and circuit breakers: not implemented in gateway configuration or package dependencies.

### Direct service-to-service communication

The Shopping Cart API registers named HTTP clients for Product and Coupon. It uses `IHttpContextAccessor` and a delegating handler to copy the current access token to downstream requests:

- Shopping Cart -> Product API
- Shopping Cart -> Coupon API

The Order API registers a named HTTP client for Product and uses the same bearer propagation pattern.

These calls use `IHttpClientFactory`, but there are no repository-defined retry, timeout, or circuit-breaker policies in the gateway or these named clients.

### Asynchronous communication

The solution includes [`Mango.MessageBus`](../Mango.MessageBus), and the Cart and Order APIs publish messages. The Email and Reward APIs consume integration events through their configured Azure Service Bus queues/topics. This is independent of Ocelot routing and remains a direct integration concern for the services involved.

### External integrations

- **Stripe:** used by Coupon and Order APIs for coupons, checkout sessions, payment intent validation, and refunds.
- **Azure Service Bus:** used for Cart email and order reward events.
- **SQL Server or EF Core databases:** owned separately by the APIs.

## 10. Advantages and Disadvantages

### Advantages

| Advantage | Mitigation or reason |
|---|---|
| Single entry point | Clients can use gateway paths and fixed public addresses |
| Simplified client routing | Clients do not need to know development ports |
| Central JWT scheme | Common issuer/audience validation is defined in one extension |
| Environment isolation | Development and Production destinations are separated by JSON files |
| Independent downstream evolution | Services own controllers, data, and domain behavior |
| Azure deployment support | Visual Studio Web Deploy ARM profile is included |

### Disadvantages and risks

| Risk | Impact | Mitigation |
|---|---|---|
| Gateway becomes a single point of failure | Public API availability depends on gateway availability | Run multiple instances behind a load balancer and add health probes |
| Added network hop | Every external API call adds proxy latency | Minimize transformations and monitor latency |
| Operational complexity | More configuration and deployment dependencies | Add configuration validation, deployment automation, and dashboards |
| Static routing bottleneck | Manual route edits and fixed hostnames delay scaling | Add service discovery or structured environment configuration |
| Configuration drift | Gateway, Ocelot, and downstream `[Authorize]` rules may disagree | Add route-policy tests and centralized contract checks |
| Secrets and policy coupling | One shared signing key can couple all services | Secure secrets and enforce consistent issuer/audience standards |
| Insufficient resilience | One slow downstream service can consume gateway resources | Add timeouts, bounded concurrency, retries, circuit breakers, and backpressure |

## 11. Scalability and Performance

### Currently implemented

- The gateway is stateless in the source: it has no in-memory business state or database dependency.
- JWT authentication is stateless and based on the presented token.
- Ocelot configuration reload is enabled with `reloadOnChange: true` in Development and Production startup.
- The production deployment can be horizontally replicated if the Azure hosting plan supports it.

### Architectural recommendations

- Run at least two gateway instances across availability zones or instances.
- Keep downstream HTTP connections pooled through framework-managed pools; consider explicit `SocketsHttpHandler` only with a measured need.
- Add caching for stable public catalog responses at the gateway or downstream CDN/API-cache layer.
- Use cache-control headers before introducing a cache to avoid exposing user-specific cart or order data.
- Set route-specific limits and timeouts.
- Measure p50/p95/p99 latency for gateway and downstream spans.
- Avoid storing session state or mutable cart state in the gateway process.

## 12. Docker and Deployment Architecture

### Current implementation

No Dockerfile or `docker-compose` file was found for `Mango.GatewaySolution`. The repository deployment evidence consists of the Azure App Service ARM template in [`profile.arm.json`](Properties/ServiceDependencies/MangoGateway%20-%20Web%20Deploy/profile.arm.json).

The template creates:

- Azure resource group `MangoMicroservice`.
- App Service `MangoGateway`.
- An S1 Standard Windows App Service plan.
- System-assigned managed identity.
- HTTPS-only App Service configuration.

```mermaid
flowchart TB
    subgraph Internet
        CLIENT[Web browser / API client]
    end

    subgraph Azure[Azure App Service deployment]
        LB[Azure HTTPS endpoint]
        GW[MangoGateway App Service]
    end

    subgraph Backends[Downstream App Services]
        P[Product API]
        C[Coupon API]
        CT[Shopping Cart API]
        O[Order API]
    end

    CLIENT -->|HTTPS| LB
    LB --> GW
    GW -->|HTTPS| P
    GW -->|HTTPS| C
    GW -->|HTTPS| CT
    GW -->|HTTPS| O
```

This diagram describes the implemented Azure deployment artifacts and expected routing topology. It does not assert that containerized deployment or all four App Services are currently running.

### Recommended container deployment

If the gateway is containerized, use a Linux .NET 8 runtime image, expose only the gateway's HTTPS edge or terminate TLS at a load balancer, and configure route destinations through environment variables or a mounted configuration source. A containerized design should still deploy gateway instances behind an ingress/load balancer and keep downstream service discovery/configuration separately managed.

## 13. Monitoring and Observability

### Implemented

- ASP.NET Core built-in logging.
- Base log configuration and Microsoft framework warning level.
- Ocelot and ASP.NET Core request pipeline execution.

### Recommended

- Structured JSON logs with timestamp, environment, route key, upstream path, downstream host, status code, and elapsed milliseconds.
- Correlation and trace IDs propagated into Ocelot and downstream HTTP calls.
- OpenTelemetry for distributed tracing and metrics.
- Metrics for request count, error count, latency percentiles, upstream/downstream status codes, and active connections.
- Health endpoints that distinguish process liveness from downstream readiness.
- Azure Application Insights or an equivalent observability platform.

Never record Authorization headers or complete JWT tokens in logs.

## 14. Practical Examples for Trainees

### Identify a gateway endpoint

Read the `Routes` array in [`ocelot.json`](ocelot.json). An entry's `UpstreamPathTemplate` is the public path and `DownstreamPathTemplate` is the service path.

Example: `/api/coupon/GetByCode/{code}` is public at the gateway and currently forwards to `/api/coupon/GetByCode/{code}` on the Coupon API.

### Trace a request

For `POST /api/cart/CartUpsert`:

1. Match the route in Ocelot JSON.
2. Confirm bearer authentication is configured on the route.
3. Trace the downstream host from port `7003` in Development or the Azure Cart host in Production.
4. Open `CartAPIController.CartUpsert`.
5. Follow database operations and the response DTO returned to the gateway.

### Add a route safely

This is an illustrative operational procedure, not existing code:

1. Add or identify the downstream controller action and HTTP method.
2. Define the upstream path and downstream path.
3. Decide whether gateway JWT authentication is required.
4. Compare the route with downstream `[Authorize]` and role attributes.
5. Add the route to both Development and Production Ocelot JSON files if the operation is public in both environments.
6. Test unauthenticated, authenticated, wrong-role, success, and downstream-failure cases.
7. Add monitoring and a route name or metadata only if supported by the chosen Ocelot version.

### Troubleshoot a failed request

- Start the gateway and all required downstream services.
- Verify `ASPNETCORE_ENVIRONMENT` selects the expected Ocelot file.
- Confirm the method appears in `UpstreamHttpMethod`.
- Confirm `UpstreamPathTemplate` matches the requested path.
- Verify downstream HTTPS certificates and hostnames.
- Inspect the bearer token issuer, audience, and expiration.
- Confirm downstream role claims match service `Roles` checks.
- Test the downstream URL directly to separate gateway routing problems from service problems.

### Test endpoints

With HTTPS development launch enabled, the gateway can be tested through Swagger only for downstream services that already expose Swagger. The gateway project itself has no Swagger/OpenAPI registration.

Example:

```text
GET https://localhost:7777/api/product
Authorization: not required by the current Product route
```

For a protected route:

```text
GET https://localhost:7777/api/cart/GetCart/{userId}
Authorization: Bearer <valid-access-token>
```

Use Postman or an HTTP client to send the exact request. Obtain a valid token from the Auth API rather than constructing or committing a token.

## 15. Best Practices and Architectural Recommendations

- Keep the gateway free of database access and core domain logic.
- Define routes consistently and validate route JSON at startup.
- Match gateway authentication and downstream authorization intentionally.
- Store secrets outside source control.
- Prefer a single JWT issuer/audience standard across all services.
- Add integration tests that run the gateway plus a test downstream server.
- Add contract tests for route templates and downstream controller paths.
- Add startup checks for required JWT configuration and route JSON validity.
- Add health and readiness endpoints to distinguish gateway process health from downstream reachability.
- Introduce rate limiting, caching, timeouts, retries, and circuit breakers with measured thresholds.
- Add correlation IDs and distributed tracing to every HTTP and message-bus boundary.
- Use HTTPS everywhere and restrict direct downstream exposure through network boundaries.
- Keep public route paths stable and version APIs deliberately.
- Avoid gateway aggregation unless it removes meaningful client fan-out and has clear timeout/failure semantics.
- Review direct service-to-service calls before migration to a service mesh or internal gateway pattern.

## 16. Common Problems and Troubleshooting

| Problem | Likely investigation |
|---|---|
| `502 Bad Gateway` | Verify downstream host/port, HTTPS certificate, DNS, and process availability. Inspect gateway/Ocelot logs. |
| `503 Service Unavailable` | Confirm the downstream service is running and reachable. Check health, capacity, or platform stop states. |
| `401 Unauthorized` | Confirm a Bearer token is present. Verify signing key, issuer, audience, and token lifetime against gateway configuration. |
| `403 Forbidden` | The token is valid but lacks a required role or claim. Check downstream `[Authorize(Roles = "ADMIN")]` or role-aware service logic. |
| Connection refused | Confirm the service is listening on the configured port and use the correct environment route file. |
| Incorrect routing | Match method and path against `UpstreamPathTemplate`. Watch for overlapping route templates and method mismatches. |
| Invalid JWT | Check token source, issuer/audience values, key rotation, clock drift, and whitespace/format of the Authorization header. |
| CORS error | Confirm whether CORS is being enforced by a browser and whether the gateway or downstream service defines allowed origins. This project has no gateway CORS policy. |
| Service timeout | Add diagnostics at both gateway and downstream boundaries; inspect downstream database, external API, and message-bus calls. |
| Configuration error | Verify `ocelot.json` or `ocelot.Production.json` exists and is valid JSON, and confirm `ASPNETCORE_ENVIRONMENT` selects the intended file. |
| Wrong production host | Check Azure App Service names, DNS, HTTPS-only settings, and Ocelot host entries. |

## 17. Developer Onboarding Guide

### Prerequisites

- .NET 8 SDK.
- Visual Studio or another ASP.NET Core development tool.
- SQL Server or configured database dependencies for downstream services.
- Running Product, Coupon, Cart, and Order APIs for gateway end-to-end testing.
- Valid JWT tokens for protected routes.

### Run locally

From the solution root:

```bash
dotnet run --project Mango.GatewaySolution/Mango.GatewaySolution.csproj
```

The HTTPS launch profile attempts to listen on `https://localhost:7777` and `http://localhost:5213`. If the profile is not applied, pass `--launch-profile "https"`:

```bash
dotnet run --project Mango.GatewaySolution/Mango.GatewaySolution.csproj --launch-profile https
```

Run each downstream API with its own launch profile or Visual Studio startup configuration.

### Configure local dependencies

1. Start Auth API and obtain a test token using your normal development credentials.
2. Confirm `ApiSettings:Issuer`, `ApiSettings:Audience`, and `ApiSettings:Secret` match the Auth and downstream service configurations.
3. Confirm Product, Coupon, Cart, and Order APIs listen on ports `7000`, `7001`, `7003`, and `7004` respectively.
4. Open `https://localhost:7777/` for a basic process smoke test.
5. Call a public Product route first, then test an authenticated Cart or Order route.

### Debugging checklist

- Set `ASPNETCORE_ENVIRONMENT=Development` for local Ocelot routes.
- Set breakpoints in `Program.cs` and `WebApplicationBuilderExtensions.cs`.
- Log or inspect route matching and downstream status codes through a debugger or HTTP tracing tool.
- Test the downstream API directly before investigating Ocelot.
- Verify the JWT appears in the `Authorization: Bearer <token>` header.
- Confirm environment variables are overriding, not duplicating, base app settings incorrectly.

### Development standards

- Keep route additions symmetric across local and production Ocelot files.
- Keep gateway code free of business logic.
- Use role and resource authorization in downstream services as the security source of truth.
- Validate route changes with HTTP tests.
- Do not commit real connection strings or secret values.
- Update this architecture document when route sets or gateway responsibilities materially change.

## 18. Glossary

| Term | Simple explanation |
|---|---|
| API Gateway | A public entry point that routes client requests to one or more backend services. |
| Reverse Proxy | A server that forwards incoming requests to internal servers and returns their responses. |
| Microservice | A deployable unit that owns a specific business capability and, ideally, its own data. |
| Middleware | ASP.NET Core components that process a request and response in a pipeline. |
| JWT | A signed JSON token used to carry identity and claim data without server-side sessions. |
| Authentication | Proving who the caller is. |
| Authorization | Deciding what an authenticated caller may do. |
| Routing | Selecting a destination and path based on method and URL. |
| Load Balancing | Distributing requests across multiple service instances. |
| Service Discovery | Automatically locating available service instances instead of using fixed hostnames. |
| Rate Limiting | Restricting how many requests a caller or route can make in a time window. |
| Circuit Breaker | A resilience mechanism that stops calls to a failing dependency and permits retries after recovery. |
| Distributed Tracing | Correlating spans and request IDs across multiple services. |
| Horizontal Scaling | Adding more instances of the gateway or service rather than increasing only one instance's size. |
| Stateless Architecture | Design in which a process does not depend on local process memory for subsequent requests. |
| Fault Tolerance | Designing systems to continue operating, degrade gracefully, or recover when components fail. |

## 19. Final Architectural Assessment

### Strengths

- Clear separation between gateway routing and downstream business logic.
- Environment-specific Ocelot configuration for Development and Production.
- Central JWT bearer configuration in a reusable extension.
- Route-level gateway authentication for cart, order, and mutation routes.
- Straightforward ASP.NET Core and Ocelot startup that is easy for trainees to trace.
- Azure App Service deployment metadata and HTTPS-only configuration.

### Weaknesses

- No gateway Swagger/OpenAPI, CORS policy, rate limiting, health checks, or structured observability.
- No retry, timeout, or circuit-breaker resilience.
- No service discovery or dynamic load balancing.
- Fixed host/port routes require manual environment updates.
- JWT secret is present in source configuration and must be replaced securely.
- Route authentication and downstream `[Authorize]` policies can drift because they are configured separately.
- Coupon public gateway routes conflict in principle with the Coupon controller's `[Authorize]` class-level attribute; gateway behavior and downstream behavior should be aligned and tested.
- `appsettings.Development.json` contains no JWT overrides and inherits the base file by normal configuration precedence.

### Security concerns

- Production secret handling must be externalized immediately.
- Direct downstream APIs must be restricted even though the gateway is the intended public entry point.
- Public routes to catalog and coupon lookup should be reviewed for sensitive data.
- The gateway must not expose internal exception details or log tokens.
- HTTPS should be enforced in both hosting and downstream communication.

### Scalability limitations

- Static Azure hostnames and fixed local ports limit discovery-driven scaling.
- No route limits or concurrency protection against bursts.
- No caching strategy for public, frequently read endpoints.
- No measured downstream timeout or bulkhead isolation.

### Technical debt

- Repetitive route JSON across Development and Production.
- Package reference uses `Microsoft.AspNetCore.Authentication.JwtBearer` preview version `8.0.0-preview.3.23177.8` alongside .NET 8 and Ocelot 19.0.2; a compatible stable package should be verified and adopted when upgrading.
- Missing automated route/configuration tests.
- No gateway health endpoint or observability instrumentation.
- No Docker build/deployment metadata despite common modern deployment patterns.

### Priority recommendations

#### High priority

1. Move JWT signing secrets to environment variables, Azure App Configuration/Key Vault, or another secret store.
2. Restrict direct downstream network exposure and maintain defense-in-depth authorization.
3. Add integration tests for every protected/public route and compare gateway policy with downstream controller policy.
4. Add health, readiness, structured logging, and correlation ID support.
5. Add route and downstream timeouts plus a clear proxy error policy.

#### Medium priority

1. Add CORS allow-list configuration.
2. Add route-specific rate limiting.
3. Add retries and circuit breakers for only the calls that have demonstrated safe retry semantics.
4. Adopt stable, compatible JWT/Ocelot package versions and remove preview dependencies.
5. Create a deployment pipeline that validates Ocelot JSON and JWT configuration before publishing.

#### Low priority

1. Add gateway-level Swagger/OpenAPI metadata if the project has a documented public API audience.
2. Introduce API versioning with a staged migration plan.
3. Add Docker support and container-native deployment configuration.
4. Introduce service discovery or an internal load-balancer model if instance counts grow.
5. Consolidate route-management tooling to reduce repeated JSON maintenance.

## Source Inventory

The analysis is based on the following gateway files:

- [`Program.cs`](Program.cs)
- [`Mango.GatewaySolution.csproj`](Mango.GatewaySolution.csproj)
- [`appsettings.json`](appsettings.json)
- [`appsettings.Development.json`](appsettings.Development.json)
- [`ocelot.json`](ocelot.json)
- [`ocelot.Production.json`](ocelot.Production.json)
- [`Extensions/WebApplicationBuilderExtensions.cs`](Extensions/WebApplicationBuilderExtensions.cs)
- [`Properties/launchSettings.json`](Properties/launchSettings.json)
- [`Properties/ServiceDependencies/MangoGateway - Web Deploy/profile.arm.json`](Properties/ServiceDependencies/MangoGateway%20-%20Web%20Deploy/profile.arm.json)

Downstream and solution context was cross-checked against [`Mango.sln`](../Mango.sln), the Product, Coupon, Shopping Cart, and Order controllers, and the named HTTP client/delegating-handler implementations.
