# ClothMarket Backend

Spring Boot REST + WebSocket backend for the ClothMarket marketplace app (React Native / Expo Android client, plus an admin web panel).

All REST endpoints live under the context path `/api`.

Deployed Link: https://upcloth-market-tanda-backend.onrender.com

## Tech stack

| Area | Technology |
|---|---|
| Language / framework | Java 17, Spring Boot 3.2 (Web, Security, Data JPA, WebSocket) |
| Database | PostgreSQL on Supabase (JPA / Hibernate, HikariCP) |
| Auth | JWT (stateless) + per-email login lockout |
| Realtime | STOMP over WebSocket (`/ws` for web SockJS, `/ws-native` for the Android app) |
| Calls | WebRTC signaling relayed over STOMP (media goes peer to peer; STUN/TURN is configured in the mobile app) |
| Media storage | Cloudflare R2, private bucket, short-lived signed URLs (AWS SDK for Java v2) |
| Email OTP | Resend REST API (signup and password reset) |
| Chatbot | Groq (OpenAI-compatible API) |
| Moderation | Sightengine (NSFW check on uploads) |
| Hosting | Render (Docker) |

## Features

- Signup and login with email OTP, password reset, brute-force lockout, JWT sessions.
- Posts / feed, user profiles, profile images.
- Chat: text and voice messages, inbox, unread counts, read and delivered status (message ticks), live updates over STOMP.
- Call signaling (offer / answer / ICE) over STOMP.
- Media in a private R2 bucket. The database stores object keys; signed URLs are generated when a response is serialized.
- Safety: report and block users, account deletion, rate limiting, content moderation.
- Consent and legal pages served by the backend (Privacy Policy, Terms, Delete Account), aligned with India's DPDP Act 2023.
- Admin panel API under `/api/admin/**`, restricted to user ids listed in `ADMIN_USER_IDS`, with an audit log.
- AI chatbot endpoint.

## Project layout

```
backend/
  pom.xml
  Dockerfile
  .env.example                 # full list of environment variables (no real values)
  docs/sql/                    # manual SQL migrations (run in the Supabase SQL editor)
  src/main/java/com/clothmarket/
    config/                    # Security, WebSocket, Jackson, CORS
    controller/                # REST + STOMP controllers
    dto/
    model/                     # JPA entities (User, Post, Message, ...)
    repository/
    security/                  # JWT filter, rate limiting, STOMP auth interceptor
    service/                   # business logic, storage, OTP, moderation, admin
  src/main/resources/
    application.properties
    legal/                     # privacy.html, terms.html, delete-account.html
```

## Requirements

- JDK 17 or newer
- Maven 3.9+
- A Supabase PostgreSQL database
- A Cloudflare R2 bucket (private) with an API token
- A Resend account and a verified sending domain (for real OTP emails)

## Quick start

1. Copy `backend/.env.example` to `backend/.env` and fill in the values. The file is loaded automatically at startup. **Never commit `.env`.**
2. Run the SQL migrations in `docs/sql/` in order in the Supabase SQL editor (see below).
3. Start the server:

```bash
cd backend
mvn spring-boot:run
```

4. The API is now at `http://localhost:8080/api`.

Run the tests:

```bash
mvn -q test
```

Build a jar:

```bash
mvn clean package
java -jar target/*.jar
```

## Environment variables

Names only. Put real values in `backend/.env` locally and in your host's environment settings in production. Never commit them.

**Required (the app refuses to start without them)**

| Variable | Purpose |
|---|---|
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | Supabase PostgreSQL connection |
| `JWT_SECRET` | JWT signing key, at least 32 characters |
| `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME` | Cloudflare R2 |

**Email OTP**

| Variable | Purpose |
|---|---|
| `RESEND_API_KEY` | Resend API key |
| `MAIL_FROM` | Sender address on a domain verified in Resend |
| `OTP_TTL_SECONDS` (default 300) | OTP lifetime |
| `OTP_MAX_ATTEMPTS` (default 5) | Wrong-code limit |
| `OTP_RESEND_COOLDOWN_SECONDS` (default 60) | Gap between resends |
| `OTP_LOG_TO_CONSOLE` (default false) | Development only. Prints OTPs to the log. Never enable in production |
| `SIGNUP_REQUIRE_OTP` (default true) | Require email OTP at signup |

**Optional / tuning**

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | 8080 | HTTP port |
| `ALLOWED_ORIGINS` | localhost:3000, localhost:5173 | CORS origins for web clients (the Android app is not affected by CORS) |
| `JWT_EXPIRATION_MS` | 604800000 (7 days) | Token lifetime |
| `WS_AUTH_REQUIRED` | true | Require a JWT on every STOMP CONNECT |
| `DB_POOL_SIZE` | 5 | Keep small for Supabase connection limits |
| `DDL_AUTO` | update | Hibernate schema mode. `update` only adds. Prefer `validate` plus SQL migrations later |
| `AUTH_MAX_FAILED_LOGINS` / `AUTH_LOCKOUT_MINUTES` | 5 / 15 | Login lockout |
| `R2_ENDPOINT` | `https://<account-id>.r2.cloudflarestorage.com` | Must not include the bucket name |
| `R2_SIGNED_URL_TTL_MEDIA_SECONDS` / `R2_SIGNED_URL_TTL_VOICE_SECONDS` | 21600 / 3600 | Signed URL lifetimes |
| `UPLOAD_MAX_IMAGE_BYTES` / `UPLOAD_MAX_VIDEO_BYTES` / `UPLOAD_MAX_AUDIO_BYTES` | 10 MB / 50 MB / 10 MB | Upload limits |
| `GROQ_API_KEY`, `GROQ_MODEL` | | Chatbot |
| `SIGHTENGINE_API_USER`, `SIGHTENGINE_API_SECRET` | | Image moderation |
| `ADMIN_USER_IDS` | empty (nobody) | Comma-separated user ids allowed to use `/api/admin/**` |
| `REPORTS_MAX_PER_DAY` | 20 | Per-user report limit |
| `LEGAL_REQUIRE_CONSENT` / `LEGAL_TERMS_VERSION` | true / 1 | Consent at signup |
| `LEGAL_COMPANY_NAME`, `LEGAL_SUPPORT_EMAIL`, `LEGAL_GRIEVANCE_OFFICER_NAME`, `LEGAL_GRIEVANCE_OFFICER_EMAIL`, `LEGAL_POSTAL_ADDRESS`, `LEGAL_EFFECTIVE_DATE` | | Fill the legal pages. They answer 503 until all are set |
| `APP_LOG_LEVEL`, `ROOT_LOG_LEVEL`, `SPRING_LOG_LEVEL`, `WS_LOG_LEVEL` | INFO / INFO / WARN / WARN | Log levels. Keep WebSocket tracing off in production |
| `TZ` | | Set to `Asia/Kolkata` on the host |

## Database migrations

Run these in the Supabase SQL editor, in order. Files are in `docs/sql/`.

| File | What it does |
|---|---|
| `001_*.sql` | Adds `users.email` and its unique index (email OTP login) |
| `002_*.sql` | Adds `users.blocked` (admin block, checked by the JWT filter) |
| `003_message_delivered.sql` | Adds `messages.delivered_at` (delivered tick) |

Run a script before starting a version of the app that needs it. A missing column fails at startup.

## API overview

Base URL: `/api`. Everything except signup, login and password reset needs `Authorization: Bearer <jwt>`.

| Group | Endpoints |
|---|---|
| Auth `/auth` | `POST /signup`, `POST /login`, `POST /forgot-password`, `POST /reset-password`, plus OTP request/verify endpoints |
| Users `/users` | `GET /search`, `GET /{id}`, `POST /{id}/profile-image`, plus block, report and account-deletion endpoints |
| Posts `/posts` | `POST /create`, `GET /feed`, `GET /user/{userId}`, `GET /{postId}`, `DELETE /{postId}` |
| Messages `/messages` | `POST /send/text`, `POST /send/voice`, `GET /chat`, `GET /chat-users/{userId}`, `GET /inbox/{userId}`, `GET /unread-count/{userId}`, `POST /mark-read`, `POST /mark-delivered` |
| Chatbot `/chatbot` | `POST /ask` |
| Admin `/admin` | Users, reports, audit log. Only for ids in `ADMIN_USER_IDS` |
| Legal | Public HTML pages for Privacy Policy, Terms and Delete Account |

The exact list and request bodies are in the `controller/` package. This table is a summary; check the controllers for the current paths.

## WebSocket / STOMP

- Endpoints: `/ws` (SockJS, web) and `/ws-native` (plain WebSocket, Android).
- Every CONNECT must send `Authorization: Bearer <jwt>` unless `WS_AUTH_REQUIRED=false`.
- Subscribe: `/topic/messages/{userId}`, `/topic/message-status/{userId}`, `/topic/call/{userId}`.
- Send: `/app/call/signal` (call offer, answer, ICE candidates).
- The STOMP interceptor only lets a user subscribe to their own topics.

Calls: this server only relays signaling. Audio and video go directly between phones using STUN and TURN servers, which are set in the mobile app's environment. Incoming calls ring only while the app is open (no push notifications yet).

## Media storage

- One private R2 bucket. Nothing is public and no custom domain is needed.
- Uploads are validated by type and size, scanned by Sightengine where enabled, and stored by object key.
- The database holds keys only. Signed URLs are created when a response is serialized, with short lifetimes (voice shorter than other media).

## Security notes

- No secret is stored in the repository. Everything comes from environment variables.
- JWT filter rejects blocked or deleted users on every request.
- Rate limiting on sensitive routes, OTP attempt limits and login lockout.
- Error responses do not include stack traces or internal messages.
- If a secret is ever pasted into chat, a ticket or a commit, rotate it.

## Deployment (Render)

- Build from the `Dockerfile` in `backend/`.
- Set all required environment variables in the Render dashboard.
- Set `TZ=Asia/Kolkata`.
- Health-check the service with a request to `/api/...` after deploy. Check the logs for a clean startup (no missing-column or missing-variable errors).
- Render's free tier sleeps when idle. The first request after a sleep is slow.

## Legal pages

Templates are in `src/main/resources/legal/`. Fill the `LEGAL_*` variables before launch. Have a lawyer review the text before publishing to the Play Store.

## Known gaps

- No push notifications (FCM), so calls and messages only alert while the app is open.
- TURN servers are set on the client side; check the `[call] TURN settings` and `ICE gathering complete ... relay=` logs when calls fail across different networks.
- Hibernate `ddl-auto=update` is used. Move to `validate` with versioned migrations before the schema grows.
