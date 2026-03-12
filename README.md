# GSP Mobile Platform

## Overview

The **GSP Mobile Platform** is a full-stack business platform comprising a cross-platform mobile application and a set of backend microservices. The system supports user authentication, product catalog management, order processing, and user management through a modular, API-driven architecture designed for maintainability and scalability.

## System Description

The platform enables end users to browse products, manage orders, and access account features from a mobile client. Backend services handle authentication, user and product data, orders, and administrative operations. Communication between the mobile app and the backend is performed over HTTP using REST-style APIs with token-based authentication.

## Architecture at a Glance

- **Client tier:** A Flutter-based mobile application (Android and iOS) built with a modular structure and clear separation between UI, business logic, and data layers.
- **API tier:** Multiple Spring Boot microservices, each responsible for a bounded domain (login, users, products, management). Services share a common library for cross-cutting concerns such as security and API contracts.
- **Data tier:** A relational database stores persistent data; a cache layer is used where appropriate to improve performance.
- **Deployment:** Backend services and data stores run as containerized components. The mobile app is distributed through standard mobile channels.

For a detailed breakdown of components, data flows, and deployment concepts, see [system-overview.md](./system-overview.md).

## Main Technologies

| Layer | Technologies |
|-------|--------------|
| **Mobile** | Flutter, Dart, Flutter Modular, BLoC, Dio |
| **Backend** | Java, Spring Boot, Gradle |
| **Data** | Relational database (SQL), in-memory cache |
| **Infrastructure** | Docker, Docker Compose |
| **Auth** | JWT (stateless, Bearer token) |

## High-Level System Flow

1. **Authentication:** The user signs in through the mobile app. The app sends credentials to the login service, which validates them and returns a JWT. The app stores the token and sends it in the `Authorization` header for subsequent requests.
2. **Authorized operations:** For product listing, order creation, user profile, and similar actions, the mobile app calls the corresponding backend service over HTTPS, including the JWT. Each service validates the token and performs the operation, optionally using the shared database and cache.
3. **Data flow:** User and product data are persisted in the database. The product service coordinates product and order operations; the user service handles profile and user-related data; the management service supports administrative and system setup tasks.

## Core Capabilities

- **User authentication:** Login and registration with token-based session handling.
- **Product catalog:** Browse and search products; view product details and categories.
- **Order management:** Create and manage orders from the mobile client.
- **User management:** Profile and account-related operations.
- **Administrative operations:** Backend support for data and system management (e.g., schema and reference data).
- **Cross-cutting:** Centralized HTTP client, error handling, and secure token storage in the mobile app; shared security and API response formats on the backend.

---

For component-level detail, data flows, and architecture diagram guidance, see [system-overview.md](./system-overview.md).
