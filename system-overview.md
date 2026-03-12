# GSP Mobile Platform — System Overview

This document describes the high-level architecture of the GSP Mobile Platform: its main components, data flows, communication patterns, and deployment model. It is intended for portfolio and technical documentation and avoids implementation or infrastructure details that could be sensitive.

---

## 1. Component Description

### 1.1 Mobile Application (Client)

The mobile application is a single codebase built with **Flutter** that targets Android and iOS. It is structured in modules and packages:

- **Shell app:** Entry point and root module that wires together shared dependencies (e.g., HTTP client, loading and cart state) and registers feature modules and routes.
- **Commons package:** Shared infrastructure and utilities: HTTP client (Dio-based), error handling, secure storage (e.g., for tokens), environment configuration, and common UI/assets. Used by all feature modules.
- **Login module:** Authentication flows: login and user registration. Communicates with the login and user backend services.
- **Home module:** Post-login experience: product listing, search, categories, cart, and order creation. Communicates primarily with the product backend service.

The app uses **BLoC** for state management and **Flutter Modular** for dependency injection and routing. Remote data is accessed through repository and data-source abstractions, keeping UI and business logic decoupled from API details.

**Responsibilities:** Provide the user interface, manage user sessions (token storage and attachment to requests), and orchestrate calls to backend APIs for auth, products, orders, and user data.

### 1.2 Backend Services (API Tier)

The backend is implemented as several **Spring Boot** applications (microservices), each with a focused domain. A **commons** library is shared across services for security, API contracts, and utilities.

| Service | Role |
|--------|------|
| **Login service** | Validates credentials and issues JWT tokens. Does not perform registration; registration is delegated to the user service. |
| **User service** | User lifecycle: registration, profile, and user-related operations. May integrate with external services (e.g., email) for notifications. |
| **Product service** | Product catalog, categories, search, and order creation/management. May call the user service for user context when needed. |
| **Management service** | Administrative and operational tasks (e.g., schema setup, reference data, system maintenance). |

All services expose **REST-style** HTTP APIs under a common path prefix (e.g., `/api/auth/...`). Authentication for protected operations is done via a **JWT filter** that reads the Bearer token from the `Authorization` header, validates signature and expiration, and extracts the user identity. The commons library provides the JWT logic and security configuration so that each service applies the same auth model.

**Responsibilities:** Implement business rules, validate and authorize requests (JWT), persist and retrieve data, and optionally use a cache for performance.

### 1.3 Data and Supporting Infrastructure

- **Relational database:** A single SQL database is used by the backend services to store users, products, orders, and related entities. Each service connects to this database; table ownership is logically separated by domain.
- **Cache:** An in-memory cache (e.g., Redis) is used for session or frequently accessed data to reduce database load and improve response times.
- **File storage:** Product or static assets may be stored on the server filesystem or equivalent; paths are configured per environment and are not exposed in this overview.

**Responsibilities:** Persist durable data, provide fast access where caching is applied, and store static assets as needed.

---

## 2. Data Flow Between Components

- **Mobile → Login service:** User submits credentials; login service validates against the database and returns a JWT. No sensitive credentials are documented here.
- **Mobile → User service:** Registration and profile operations. Requests include the JWT when the user is authenticated.
- **Mobile → Product service:** Product listing, search, categories, and order creation. All authenticated requests carry the JWT so the backend can identify the user and enforce authorization.
- **Mobile → Management service:** Used for administrative or setup operations when required by the product or processes; access is controlled by the same auth mechanism.
- **Product service → User service:** The product service may call the user service to resolve user information when processing orders or other cross-domain operations.
- **All services → Database:** Services read and write their domain data; the database is the system of record.
- **Services → Cache:** Selected services use the cache for session or hot data; reads and writes follow a cache-aside or similar pattern at a conceptual level.

Data flows are **request–response**: the mobile app or a backend service initiates an HTTP request and consumes the response. There is no documented use of message queues or event streaming in this high-level overview.

---

## 3. Communication Protocols (Conceptual)

- **Client–server:** HTTP/HTTPS. The mobile app acts as the client; backend services act as servers. All production traffic is assumed to use TLS.
- **Authentication:** Bearer token (JWT) in the `Authorization` header. The login service issues the token; other services only validate it. No cookies or server-side sessions are used for API auth in this design.
- **API style:** REST-like: JSON request and response bodies, standard HTTP methods (GET, POST, PUT, etc.), and HTTP status codes to indicate success or failure.
- **Inter-service:** When one backend service calls another (e.g., product → user), communication is also HTTP/HTTPS with the same JWT or an internal token passed along, depending on internal design (not specified here to avoid implementation detail).

No internal endpoints, hostnames, or ports are listed; only the conceptual use of HTTP, JWT, and JSON is described.

---

## 4. Deployment Concept

- **Backend and data:** Services and the database (and cache) run as **containers**. Orchestration is done with **Docker Compose** (or equivalent): one composition defines the relational database, cache, and each microservice. Services depend on the database and cache being available at startup. Configuration (e.g., database URL, cache host) is provided via environment variables or config files, not hardcoded.
- **Network:** Services communicate over a private network (e.g., Docker network). External access to the APIs (e.g., for the mobile app) is achieved through a reverse proxy, load balancer, or secure tunnel; the exact mechanism is an deployment detail and is not specified here.
- **Mobile app:** Built as standard Flutter artifacts (e.g., APK, AAB, IPA) and distributed through app stores or enterprise channels. The app is configured with the base URLs of the backend APIs for each environment (e.g., development, production) via configuration or environment-specific builds; no URLs or secrets are documented here.

This section describes only the **concept** of deployment (containers, Compose, external access, mobile distribution), not specific environments, domains, or credentials.

---

## 5. Architecture Diagram Description (for `architecture.png`)

The following description is intended for generating a high-level architecture diagram (e.g., `architecture.png`) for portfolio or documentation use. It avoids sensitive or proprietary detail and focuses on boxes and arrows.

### 5.1 Suggested Diagram Content

**Title:** GSP Mobile Platform — High-Level Architecture

**Elements to include:**

1. **Mobile client (left or top)**  
   - Single box: “Mobile App (Flutter)”.  
   - Optional sub-label: “Android / iOS”.

2. **Backend services (center)**  
   - Four boxes in a row or a small cluster:  
     - “Login Service”  
     - “User Service”  
     - “Product Service”  
     - “Management Service”  
   - Optional: a lighter box or label “Spring Boot” to indicate technology.

3. **Shared backend component**  
   - A smaller box or layer: “Commons (JWT, API contracts)” connected to or overlapping the four services to show shared library usage.

4. **Data layer (right or bottom)**  
   - One box: “Relational Database (SQL)”.  
   - One box: “Cache (e.g. Redis)” or “In-memory cache”.

5. **Arrows and labels**  
   - **Mobile App → Login Service:** “HTTPS / JWT issuance”.  
   - **Mobile App → User Service:** “HTTPS / JWT”.  
   - **Mobile App → Product Service:** “HTTPS / JWT”.  
   - **Mobile App → Management Service:** “HTTPS / JWT” (if shown).  
   - **Product Service → User Service:** “HTTP (internal)” or “Inter-service call”.  
   - **Each backend service → Database:** “SQL”.  
   - **One or more services → Cache:** “Cache read/write”.

6. **Optional**  
   - A “Secure tunnel / Reverse proxy” or “External access” box between the mobile app and the backend cluster to indicate that the client does not talk directly to internal addresses.  
   - A light “Docker / Compose” boundary around backend services and data stores to suggest containerized deployment.

**Style suggestions:**  
- Use clear, readable fonts and contrasting colors for client, backend, and data.  
- Prefer simple rectangles and straight arrows; avoid showing internal ports, URLs, or environment names.  
- Keep the diagram generic enough to be used in a public portfolio without exposing infrastructure or business secrets.

Using this description, a diagram can be drawn in any tool (e.g., draw.io, Mermaid, or image generation) and saved as `architecture.png` in the same directory as this document.
