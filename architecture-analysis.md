# GSP Repository Analysis — Architecture, Dependencies, and Purpose

This document summarizes the analysis of the current repository to infer the **architecture**, **main dependencies**, and **system purpose**. It does not expose sensitive data or proprietary implementation details.

---

## 1. Repository Structure

The monorepo is organized into three main areas:

| Path | Content |
|------|---------|
| **`gsp_backend/`** | Java backend: Spring Boot microservices + shared library |
| **`gsp_mobile/`** | Flutter mobile application: app shell + modules (commons, login, home) |
| **`gsp-mobile-platform/`** | High-level documentation (README, system-overview, this analysis) |

There is no single root `settings.gradle`: each backend microservice is an independent Gradle project that includes the `commons-app` library via `includeBuild '../commons-app'`.

---

## 2. System Purpose

The **GSP** system is a **business platform (e-commerce / B2B)** that provides:

- **Authentication and users:** registration, login, password recovery, profiles, and user types.
- **Product catalog:** products with categories, units, prices, stock, photos, and visibility; search by name; products by category and featured items.
- **Orders:** order creation with line items, taxes, payment and shipping types, exchange rates; purchase history and orders per client.
- **Administrative management:** table creation/deletion, initial data load, backups (manage-app); common options (commons) used by other services.
- **Communications:** email sending (e.g. password recovery, notifications) via SendGrid from user-app and product-app.
- **Exchange rate:** management of exchange rate used in orders and pricing.

End users interact via a **mobile app** (Flutter); business logic and data live in **microservices** that share a relational database and a cache layer.

---

## 3. Inferred Architecture

### 3.1 Overview

- **Client:** a single Flutter app (Android/iOS) with feature modules (login, home) and a shared `commons` package.
- **API:** four independent Spring Boot applications (login-app, user-app, product-app, manage-app), each with its own `build.gradle` and `settings.gradle`, depending on the **commons-app** library for security (JWT), user models, options, mail, etc.
- **Data:** a shared **MySQL** database for all services; **Redis** for cache; static file storage (product photos, backups) on the server filesystem.
- **Deployment:** Docker containers (one per service); orchestration with Docker Compose (and a Raspberry variant). Each service is built with its own Dockerfile and the `commons-app` folder is mounted in the container.

### 3.2 Backend (gsp_backend)

| Application | Main responsibility | Relevant Gradle dependencies |
|-------------|---------------------|------------------------------|
| **login-app** | Login (validate credentials, issue JWT) | Spring Boot Web, JPA, Security, JJWT, MySQL, commons-app |
| **user-app** | Users (registration, profile, password recovery, email) | Same + SendGrid (via commons) |
| **product-app** | Products, categories, orders, order details; can call user-app (WebClient) | Same + WebFlux (HTTP client), Hibernate Types (JSON), SendGrid |
| **manage-app** | Administration (tables, initial data, CSV/Excel backups) | Same + Apache Commons (CSV, Lang), POI, Tika, JDBC |
| **commons-app** | JWT, security filter, models (UserDb, TypeUser, Unit, Status, etc.), OptionsService, MailService | Spring Security, JJWT, JPA, MySQL, SendGrid |

- **Database:** all services point to the same MySQL schema (`gsp`); entities are split between commons (user, type_user, etc.) and each app (product, order, order_details in product-app).
- **Inter-service communication:** product-app can call user-app over HTTP (WebClient) to validate the user; user-app URL is configured via environment variable (e.g. `USER_APP_URL` in Docker).
- **Security:** stateless JWT; filter in commons validates Bearer token on protected routes; routes under `/api/auth/**` configured as permitAll (business validation is done in each controller).

### 3.3 Mobile (gsp_mobile)

- **gsp_app:** app shell that loads environment variables (`.env`), initializes Firebase, injects `CommonsModule`, `LoginModule`, `HomeModule`, and starts with `ModularApp` and modular routes.
- **commons:** HTTP (Dio), error handling, secure storage (token), base BLoC, shared widgets, domain models and DTOs (products, orders, user, options, exchange rate), constants and utilities.
- **login:** login and registration flows; remote datasources calling login-app and user-app; BLoC for login state.
- **home (module_home):** catalog (list, search, by categories), product detail, cart, order creation and detail, purchase history, orders by client, exchange rate, password recovery, product edit; multiple BLoCs (Home, Cart, Search, Order, ExchangeRate); datasources talking to product-app and manage-app (exchange rate).

Mobile layer structure: **presentation** (pages, BLoC) → **domain** (repositories, use cases, entities) → **data** (repository impl, remote datasources, request/response models). Dependency injection and routing are done with Flutter Modular.

### 3.4 Summarized Data Flow

1. User opens the app → loads `.env` and Firebase → login or home screen depending on session.
2. Login: app sends credentials to **login-app** → JWT → app stores token and sends it in the `Authorization` header on subsequent requests.
3. Registration: app sends data to **user-app** (createUser).
4. Products / orders / search: app calls **product-app** (getAllProducts, searchProductByName, createOrder, etc.) with JWT.
5. Options / user: app may use **user-app** and logic in **commons-app** (options by email, etc.).
6. product-app, when processing orders or validating user, may call **user-app** via WebClient.
7. All services read/write **MySQL** and use **Redis** (configured in Compose); user-app and product-app send email with **SendGrid** (commons).

---

## 4. Main Dependencies

### 4.1 Backend (Java 17, Spring Boot 3.4.x)

- **Framework:** Spring Boot (Web, Data JPA, Security, Logging, DevTools), dependency management with Gradle.
- **Security:** Spring Security, JJWT (api, impl, jackson) for JWT.
- **Persistence:** MySQL (connector 8.0.33), H2 for tests, JPA/Hibernate.
- **Commons:** Jackson, Lombok; SendGrid (commons-app); in product-app: WebFlux (WebClient), json-simple, Hibernate Types (JSON columns).
- **Manage-app:** Apache Commons Lang, Commons CSV, Apache POI (Excel), Apache Tika.
- **Build:** Gradle; each service produces an executable JAR (`app.jar`) with its own main class.

### 4.2 Mobile (Dart 3.6+, Flutter)

- **Core:** Flutter SDK, flutter_modular (routes and injection), flutter_bloc (state).
- **Network and data:** dio, dartz (Either for errors), flutter_dotenv (.env).
- **Security and storage:** flutter_secure_storage (token).
- **UI and assets:** google_fonts, flutter_svg, cupertino_icons.
- **Firebase:** firebase_core, firebase_auth (optional for social auth); google_sign_in.
- **Utilities:** equatable, package_info_plus, url_launcher (e.g. WhatsApp), pretty_dio_logger (debug).

The `login` and `home` modules depend on `commons` via local path; the main app depends on `commons`, `login`, and `module_home`.

### 4.3 Infrastructure

- **Database:** MySQL 5.7 (container).
- **Cache:** Redis 6 Alpine.
- **Containers:** Docker; Docker Compose for MySQL, Redis, and the four microservices; variant `docker-compose-raspberry.yml` for ARM.
- Services expose different ports (manage 9070, login 9060, user 9080, product 9090) and Compose injects DB URLs, Redis, SendGrid, and for product-app the user-app URL.

---

## 5. Conclusions

- **Architecture:** distributed client–server system: Flutter app + four Spring Boot microservices sharing a common library, a MySQL database, and Redis; HTTP/REST and JWT communication; communication between product-app and user-app via WebClient.
- **Key dependencies:** Spring Boot 3, Java 17, Flutter/Dart 3.6+, BLoC, Modular, Dio, JWT, MySQL, Redis, SendGrid, Docker.
- **Purpose:** business platform (e-commerce/B2B) for user management, product catalog, orders, exchange rate, and administrative tasks, with the primary experience on a cross-platform mobile application.

This analysis serves as a technical reference and for portfolio use; it does not include secrets, internal URLs, or sensitive deployment details.
