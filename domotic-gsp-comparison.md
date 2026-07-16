# Domotic vs GSP — Comparative Engineering Study

**Scope:** Internal engineering comparison between Domotic (home automation) and GSP (e-commerce). Domains differ; focus is on reusable product maturity, auth, architecture, and engineering practices.

**Sources analyzed:**
- `/Users/carlossaldiviaabreu/Documents/GitHub/Domotic/domotic_backend`
- `/Users/carlossaldiviaabreu/Documents/GitHub/Domotic/domotic_mobile`
- `/Users/carlossaldiviaabreu/Documents/GitHub/GSP/gsp_backend`
- `/Users/carlossaldiviaabreu/Documents/GitHub/GSP/gsp_mobile`

---

## 1. Executive summary

Both products share the same **mobile DNA**: Flutter monorepo (`app` + `commons` + `login` + `home`), Clean Architecture, flutter_modular, BLoC, Dio, dartz Either, secure storage, and a shared `{ code, error, message, data, messageBusiness }` API envelope.

| Dimension | Domotic (more mature as product) | GSP (e-commerce) |
|-----------|----------------------------------|------------------|
| Backend shape | Monolithic Flask API | Spring Boot microservices |
| Product ops | Strong (AGENTS.md, schedulers, manage-db, Postman as contract) | Weaker documentation / ops checklists |
| Auth UX | Splash + initLoadData + version gate + global session bus | Splash + session restore; weaker global 401 handling |
| Security perimeter | JWT required per route + single-session `currentToken` | `/api/auth/**` permitAll; manual `validateUser` per controller |
| Email / reset | No self-service email reset | SendGrid + reset password endpoint |
| Push / FCM | Mature FCM + force_logout actions | Firebase present; less productized |
| Tests | Integration tests on login flows | Mostly empty scaffolds |

**Bottom line:** Port Domotic’s **product maturity patterns** (session handling, bootstrap, docs, fail-fast config, contract discipline, account deletion, role shell) into GSP. Do **not** copy Domotic’s weak crypto (MD5) or missing email reset — GSP is already ahead there in intent; harden both.

---

## 2. How Domotic works (important vertebrae)

### 2.1 Backend (Flask monolith)

- **Stack:** Flask + Flask-JWT-Extended + PyMySQL + Redis + MQTT + Firebase Admin + APScheduler.
- **Auth:** JWT bearer; login requires `email`, `password`, `fcmToken`; token stored in `user.currentToken` (single active session).
- **Registration:** `POST /user/registerPending` → staging table `user_not_verified` → admin approval via `verifyUser` → promote to `user`.
- **Roles:** `admin`, `guest`, `client`, `technical` (+ host on mobile) — enforced with imperative helpers (`verifyAdmin`, `validateUser`).
- **Response contract:** `Utils.responseModel` → stable envelope with `messageBusiness`.
- **Ops maturity:** `env_validation.py` fail-fast; manage-db create/drop/CSV backup; background schedulers; `AGENTS.md` as architecture law; Postman as HTTP contract reference.

### 2.2 Mobile (Flutter)

- **Bootstrap:** Splash loads `GET /user/initLoadData` (company, versions, types) + reads secure storage session → home or login.
- **Auth:** Email/password + Google/Apple (Firebase) → `registerPending` / `login`; token in secure storage.
- **Session expiry:** HTTP layer emits `ErrorTokenExpired` / `ErrorForbidden` streams; `main.dart` shows dialog and clears storage → login.
- **Shell:** Role-aware footer/drawer (`FooterItem`, `MainShellPage`).
- **FCM:** Token on login; push actions including `force_logout`.
- **Layers:** presentation → domain → data with `ApiNetwork` Either pipeline.

---

## 3. How GSP works (important vertebrae)

### 3.1 Backend (Spring Boot microservices)

- **Services:** login-app, user-app, product-app, manage-app + commons-app (JWT, security, shared models, mail).
- **Auth:** Login issues JWT (`Bearer` + token in `access_token`); register via `createUser` on user-app; reset password with old password + SendGrid emails.
- **Security gap:** `SecurityConfig` permits all `/api/auth/**` (where nearly all APIs live); JWT filter validates if token present but does not fail-closed or set `SecurityContext`.
- **Data:** Shared MySQL + Redis (Compose); product may call user via WebClient.
- **Passwords:** MD5 (same legacy weakness as Domotic).

### 3.2 Mobile (Flutter)

- Same modular skeleton as Domotic (`gsp_app`, `commons`, `login`, `home`).
- Multi-base-URL client (login / user / product from `.env`).
- Splash session restore exists; 401 handling is more dialog-driven and less centralized than Domotic’s stream bus.
- Cart / products / orders / exchange rate are the e-commerce domain modules.
- Google sign-in path is fragile (hardcoded password fallback / `noAccessToken` for Google sessions).

---

## 4. Side-by-side comparison

### 4.1 Auth & users

| Topic | Domotic | GSP | Recommendation for GSP |
|-------|---------|-----|------------------------|
| Register | Pending + admin approve | Direct `createUser` | Keep open register for e-commerce; optionally add email verification |
| Login | JWT + FCM token + single session | JWT | Add FCM if push needed; single-session optional |
| Password reset | Missing | Exists (old password + email) | Keep & improve (forgot-password email link) |
| Social auth | Firebase → registerPending → login | Fragile Google path | Port Domotic’s clearer social orchestration; fix server-side ID token verify |
| Account delete | `deleteAccount` (App Store) | Not equivalent maturity | **Implement** (Apple requirement if shipping iOS) |
| Session revoke | `currentToken` mismatch → 403 | No server revoke | Consider refresh tokens or denylist |
| Security perimeter | `@jwt_required` per route | permitAll + manual checks | **Fail-closed** Spring Security for protected routes |

### 4.2 Mobile architecture

| Topic | Domotic | GSP | Recommendation |
|-------|---------|-----|----------------|
| Package split | Same pattern | Same pattern | Keep; align naming/docs |
| Global session bus | Strong (`ErrorTokenExpired` in `main.dart`) | Weaker | **Port Domotic pattern** |
| Splash bootstrap | `initLoadData` + version gate | Session check only | Add remote config / min version |
| Secure storage recovery | `safeResetOnCorruption` | Basic storage | Port recovery |
| Role-aware shell | Mature | Simpler e-commerce shell | Add roles if admin/client differ |
| HTTP auth | Per-request `getGlobalHeaders` | Same | Later: Dio interceptor |
| Integration tests | Login flows exist | Empty | Add smoke auth tests |

### 4.3 Backend engineering

| Topic | Domotic | GSP | Recommendation |
|-------|---------|-----|----------------|
| Shape | Monolith (fits IoT + MQTT) | Microservices (fits e-commerce) | Keep microservices |
| Env validation | Fail-fast | Partial / secrets in repo | Add fail-fast + secrets out of git |
| Error codes / messages | Centralized constants | Ad-hoc numbers | Shared error catalog |
| Search safety | Column whitelist | Ad-hoc | Port whitelist idea |
| Docs | `AGENTS.md`, Postman-as-contract | README ops-heavy | Add AGENTS / architecture rules |
| Observability | Logs + schedulers | File logs | Actuator + health |
| Password hashing | MD5 | MD5 | **Upgrade both to bcrypt/Argon2** |

---

## 5. Improvements to implement in GSP (prioritized)

### P0 — Security & App Store readiness

1. **Fail-closed API security**  
   Split public routes (`/api/public/**`: login, register, health) from protected (`/api/**`). JWT filter must reject missing/invalid tokens and populate `SecurityContext`.

2. **Upgrade password hashing**  
   Replace MD5 with bcrypt or Argon2; migrate existing hashes on next login or forced reset.

3. **Fix Google / social auth**  
   Verify ID token server-side; issue real JWT; remove hardcoded password fallbacks and `noAccessToken`.

4. **Account deletion**  
   Implement self-service delete (Apple Guideline) with cascade of user orders/PII policy.

5. **Remove secrets from repo**  
   JWT secret, DB passwords, SendGrid keys → env / secret manager only.

### P1 — Mobile product maturity (from Domotic)

6. **Global auth error bus**  
   Port Domotic’s HTTP → stream → `main.dart` dialog → clear storage → `/login` for 401/session revoked.

7. **Splash remote bootstrap**  
   `initLoadData`-style endpoint: min app version, feature flags, company info; force update dialog.

8. **Secure storage corruption recovery**  
   Boot-time `safeResetOnCorruption` equivalent.

9. **Consistent logout paths**  
   One `logout()` used by drawer, 401 dialog, blocked user, and (if FCM) force_logout — always clear the same keys.

10. **Dio auth interceptor (optional but high leverage)**  
    Inject Authorization automatically; reduce missed headers on new endpoints.

### P2 — Backend product maturity (from Domotic)

11. **Shared error catalog**  
    Enum/registry of `code` + `messageBusiness` in commons (mobile can map the same codes).

12. **HTTP semantics**  
    Prefer real 401/403/404/422 alongside envelope (JWT filter already does 401; align controllers).

13. **Bean Validation**  
    Replace `Map` bodies with DTOs + `@Valid` on login/register/order create.

14. **Env validation at startup**  
    Fail fast if required env vars missing (per service).

15. **AGENTS.md / architecture rules**  
    Document API contract stability, Postman as contract, “do not break messageBusiness”, microservice boundaries.

16. **Health & readiness**  
    Spring Actuator health endpoints behind management port; Compose healthchecks.

### P3 — Quality & ops

17. **Auth integration tests** (mobile) and controller/security tests (backend).  
18. **Refresh tokens** or short-lived access + refresh for mobile.  
19. **Rate limiting** on login/register.  
20. **Forgot-password email link** (Domotic lacks this; GSP should go beyond “change with old password”).  
21. **Optional B2B pending approval** only if GSP sells to businesses needing admin verification (Domotic pattern).

---

## 6. What NOT to copy from Domotic into GSP

| Domotic pattern | Why not for GSP |
|-----------------|-----------------|
| Flask monolith | GSP already has microservice split suited to e-commerce |
| MQTT / ESP / node cache | Domain-specific to domotics |
| Per-user `urlApp` multi-host | Domotic multi-tenant hosting; GSP uses fixed service URLs |
| Aggressive purge of all pending users every 6h | Dangerous for e-commerce registrations |
| MD5 passwords | Legacy — upgrade, don’t replicate |
| Missing forgot-password | GSP should keep and improve email flows |
| Social login via env admin password | Security smell — fix rather than copy |

---

## 7. Suggested adoption roadmap (pragmatic)

**Sprint A — Trust & store readiness**  
P0 items 1–5 (security perimeter, hashing, social auth, delete account, secrets).

**Sprint B — Mobile session UX**  
P1 items 6–9 (global session bus, splash bootstrap, storage recovery, logout consistency).

**Sprint C — Backend discipline**  
P2 items 11–16 (error catalog, validation, env gate, AGENTS.md, health).

**Sprint D — Hardening**  
P3 tests, refresh tokens, rate limits, forgot-password links.

---

## 8. Conclusion

Domotic is more mature as a **shipped product**: bootstrap, session UX, role shell, FCM, ops docs, and contract discipline. GSP is stronger in **backend topology** (microservices, email) but weaker in **security perimeter**, **session handling**, and **engineering guardrails**.

The highest-ROI path is not to merge domains, but to **transplant Domotic’s product vertebrae** into GSP while **hardening crypto and Spring Security** beyond what either project has today.
