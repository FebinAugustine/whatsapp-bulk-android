# Frontend Agent Instructions

(Full content from FILE 2 — frontend-agent-instructions.md above)

# FILE 2 — `frontend-agent-instructions.md`

## Purpose

A step-by-step instruction set for an AI frontend developer agent (Android/Kotlin/Jetpack Compose) to implement the Android app for Bulk WhatsApp Sender. Includes the backend requirements reference so the agent knows exact API contracts, plus precise dependency versions to install.

---

## Project summary (short)

Android app (Kotlin + Jetpack Compose + MVI) to import contacts (CSV/XLSX), create/send bulk WhatsApp messages (text/media), schedule sends at intervals, show per-contact delivery status, support group contact scraping (via AccessibilityService) and run long-running send loop via ForegroundService/WorkManager. It must support two integration modes: client-side automation (device runs AccessibilityService; polls backend for work) and Business API (interacts only with backend, which calls WhatsApp).

---

## Latest recommended platform & dependency versions (install & pin these; verify before every major release)

* **Kotlin (language/compiler)**: **2.2.0** (stable release — June 23, 2025). Use matching Kotlin plugin in Gradle. ([The JetBrains Blog][9])
* **Ktor (HTTP client)**: **3.3.0** (client/server library, compatible with Kotlin 2.x). Use `io.ktor:ktor-client-core`, appropriate Android engine, and serialization plugin. ([GitHub][10])
* **Koin** (Dependency Injection): **4.1.x** (Koin 4.1 stable 2025). Use Koin compose integration. ([blog.kotzilla.io][11])
* **Jetpack Compose**: use the **Compose BOM 2025.08.00** (Compose 1.9 modules). Use `implementation(platform("androidx.compose:compose-bom:2025.08.00"))` for consistent versions. ([Android Developers Blog][12])
* **Room**: **2.8.1** (local DB for queues/entities). ([Android Developers][13])
* **WorkManager**: **2.10.5** or latest stable (for scheduled tasks). ([Android Developers][14])
* **kotlinx.serialization**: **1.9.0** (JSON serialization) — use with Ktor. ([Maven Repository][15])
* **kotlinx.coroutines**: **1.10.2** (core & android) — align coroutine version with Kotlin. ([Maven Repository][16])
* **Apache POI (for XLSX parsing)**: **5.4.1** (or latest). Use only on background worker threads. ([poi.apache.org][7])
* **OpenCSV** (CSV parsing): **5.12.0**. ([Maven Repository][17])
* **libphonenumber** (phone validation): Java/Kotlin lib version **9.x** (9.0.15 or latest). Validate phone numbers client-side and server-side. ([Maven Repository][8])

---

## Prerequisites (dev machine)

1. Android Studio (latest stable; Narwhal/2025.1.x recommended). Keep Gradle and AGP aligned with Compose BOM. ([Android Studio Release Updates][18])
2. JDK 21 or JDK 17 for toolchain (match backend recommendations). ([openjdk.org][2])
3. Repo `whatsapp-bulk-android` (private).
4. Device/emulator farm for accessibility tests (physical devices are required for AccessibilityService reliability).

---

## Frontend architecture constraints (must follow)

* Use **Clean Architecture** (Presentation / Domain / Data) + **MVI** pattern.
* DI: **Koin** modules.
* Network: **Ktor** client with JSON (kotlinx.serialization) and JWT auth interceptor.
* Local queue: **Room database** with entities `ContactEntity`, `JobItemEntity`.
* Background execution: `WorkManager` for maintenance; `ForegroundService` for active sending loop. Accessibility actions must be implemented in `AccessibilityService`.
* Use `EncryptedSharedPreferences` (or Android Keystore) for storing tokens and device keys.

---

## Backend requirements reference (must be implemented and tested against these endpoints)

Frontend will integrate with backend endpoints exactly as written here — this is mandatory:

* `POST /api/v1/auth/signup` — `{ email, password }` → `201`
* `POST /api/v1/auth/login` — `{ email, password }` → `200 { accessToken, refreshToken }`
* `POST /api/v1/contacts/import` — multipart file (.csv/.xlsx) → `202 { importJobId }`
* `GET /api/v1/contacts` — list contacts
* `POST /api/v1/jobs` — create job (messageTemplate, media[] URLs, integration: client|business_api, intervalSec) → `201 { jobId }`
* `POST /api/v1/jobs/{jobId}/start` and `/pause` → control job lifecycle
* `POST /api/v1/devices/{deviceId}/poll` — (device) returns next item
* `POST /api/v1/devices/{deviceId}/report` — (device) reports send results
* SSE/WebSocket `/api/v1/stream` — subscribe for per-item updates.
* `POST /api/v1/webhook/whatsapp` — backend-only (no direct frontend call) — backend will handle.

(These are the same endpoints the backend agent is required to implement — align with backend agent before release.)

---

## Milestones & step-by-step tasks (frontend agent)

### M1 — Repo skeleton + build (day 0–2)

1. Create `whatsapp-bulk-android` repo with Kotlin DSL Gradle files. Add `README.md`.
2. Set project Kotlin version **2.2.0** and Compose BOM `2025.08.00`. Configure `build.gradle.kts` (app module) with Koin, Ktor, Room, WorkManager, kotlinx serialization. ([The JetBrains Blog][9])
3. Add CI (GitHub Actions) for lint and unit tests (Gradle tasks).

**Acceptance**: Project builds in CI; `./gradlew assembleDebug` succeeds.

---

### M2 — Auth screens + secure token store (day 2–5)

1. Implement Auth UI (SignUp/SignIn). Store access & refresh tokens in `EncryptedSharedPreferences` and refresh automatically when expired.
2. Build `ApiClient.kt` (Ktor) with an auth interceptor attaching `Authorization: Bearer <token>` to requests; handle 401 by refreshing token. Use `kotlinx-serialization` for DTOs. ([Maven Repository][15])

**Acceptance**: User can sign up and sign in; API calls succeed with a valid token.

---

### M3 — Import CSV/XLSX UI + parser (day 4–10)

1. Implement file picker and `ImportPreviewScreen` that maps CSV/XLSX columns to `(name, phone)` fields. Use **OpenCSV 5.12.0** for CSV and **Apache POI 5.4.1** for XLSX parsing; parsing runs in coroutine `Dispatchers.IO`. ([Maven Repository][17])
2. Validate phone numbers with `libphonenumber` (local validation) and show preview/dedup before upload. ([Maven Repository][8])
3. Upload file to backend `/api/v1/contacts/import` (multipart) or upload to S3 via signed upload (if backend instructs) and pass file URI.

**Acceptance**: Import preview shows parsed rows; after upload the backend returns an `importJobId`.

---

### M4 — Contact list UI + local DB (day 8–12)

1. Implement Room entities and DAOs: `ContactEntity`, `JobItemEntity`, `ContactDao`, `JobItemDao`. Use Room **2.8.1**. ([Android Developers][13])
2. Display contacts, allow selection, and attach to job creation.

**Acceptance**: Contacts persist locally and are visible offline.

---

### M5 — Job creation UI & template editor (day 10–16)

1. `JobCreateScreen`: message body (template variable support `{{name}}`), media picker (images, videos, docs), choose integration (`client|business_api`), set `intervalSec`. For media, upload to backend (S3) and store returned signed URL in job.
2. POST to `/api/v1/jobs` to create the job.

**Acceptance**: Job is created and listed in `JobMonitorScreen`.

---

### M6 — Sending architecture (client automation) (day 14–28)

1. Implement `SendForegroundService` and a `DeviceWorker` orchestrator: the worker polls backend `/devices/{deviceId}/poll` for assigned items and writes device-local queue into Room.
2. Implement `AccessibilityService` + `AccessibilitySendController` that: opens WhatsApp chat, pastes text, attaches media (via content URI), and triggers the send button. Build robust selectors for multiple WhatsApp versions; handle failures and fallback by surfacing manual interactions to the user. **Caveat:** This approach can be brittle and risks account suspension — display strong in-app warnings and require user confirmation/full consent.
3. Use `WorkManager` for periodic sync and background maintenance; but rely on `ForegroundService` to keep send loop alive while active (visible notification). Use `intervalSec` between sends.

**Acceptance**: On a test device, start a job of 5 contacts — the device automatically opens WhatsApp, sends messages at the configured interval, and reports results to backend via `/devices/{id}/report`.

---

### M7 — Business API flow (frontend) (day 16–20)

1. For Business API integration, the app just calls backend `/jobs` and observes statuses via SSE. No Accessibility actions used.
2. Implement SSE/WebSocket client using Ktor to subscribe to `/api/v1/stream` and update UI in real time.

**Acceptance**: App receives live updates for a mock Business API job and shows per-contact statuses (sent, delivered).

---

### M8 — Group scraping via AccessibilityService (day 18–26)

1. Implement `GroupScraperService` (runs under explicit user prompt): navigate to group info screen in WhatsApp, parse participant list via Accessibility nodes, extract names and phone numbers (normalize), present preview to the user with explicit consent checkbox before uploading. Tag contacts source as `scrape`. Log provenance.
2. Rate-limit scraping activity and make it opt-in.

**Acceptance**: Scraped group list appears in preview; after confirmation data is uploaded to backend `contacts` collection with `source=scrape`.

---

### M9 — Monitoring, device registration & QA (day 24–30)

1. Implement device registration flow (get `deviceId` and API key) and store it securely.
2. Add `DeviceStatusScreen` to show active job and send progress.
3. Test on a variety of Android OS versions and OEMs (Samsung, Xiaomi, OnePlus) — Accessibility behaviors differ; adjust selectors per OEM.
4. Add automated tests for import parsing and business-mode flows. Accessibility flows require manual/device tests.

**Acceptance**: Device remains sending after screen-off (ForegroundService) and recovers after app restart/reboot; report runs to backend and UI updates reflect backend statuses.

---

## Integration & acceptance tests that frontend agent must run

* **Auth flow**: sign up + login -> get JWT; check token auth against `/api/v1/contacts`.
* **Import**: upload `.csv` and `.xlsx` files — ensure backend returns `importJobId` and contacts appear after import.
* **Job create→start**: create job and start → verify SSE updates appear (or `/jobs/{jobId}/status`).
* **Device send test**: run a job with 5 phone numbers on a single physical device (test numbers that can receive messages). Verify messages are delivered and backend shows statuses.
* **Scrape test**: join a test WhatsApp group, run scraper, confirm preview and upload.

---

## Local dev & quick start commands (Android)

Create project skeleton (Gradle Kotlin DSL):

```bash
# Android Studio new project recommended; sample gradle properties to set:
# Kotlin version
kotlin_version=2.2.0
# Compose BOM
compose_bom=2025.08.00
# Room
room_version=2.8.1
# Ktor
ktor_version=3.3.0
# Koin
koin_version=4.1.0
```

Ktor client setup example (ApiClient.kt skeleton):

```kotlin
val client = HttpClient(Android) {
  install(ContentNegotiation) { json(Json { ignoreUnknownKeys = true }) }
  install(Auth) { bearer { loadTokens { BearerTokens(accessToken, refreshToken) } } }
  // timeouts, logging, retry, etc.
}
```

Koin app module (AppModule.kt skeleton):

```kotlin
val appModule = module {
  single { provideKtorClient(get()) } // binds the client
  single { AppDatabase.getInstance(get()) }
  single<ContactsRepository> { ContactsRepositoryImpl(get(), get()) }
  viewModel { AuthViewModel(get()) }
}
```

---

## Security & policy reminders (must be enforced in app)

* Always surface explicit recipient consent before sending bulk messages or scraping contacts. Keep logs showing when consent was obtained.
* Show an in-app warning that accessibility-driven automation may lead to account restrictions; require an explicit “I accept responsibility” checkbox before enabling automation.
* Use `EncryptedSharedPreferences` or Android Keystore for tokens and device keys.

---

## Deliverables (what the agent must produce in repo)

* Android project with modular layout (presentation/domain/data), Koin DI module, Ktor client, Room DB, Accessibility & ForegroundService implementations, and UI screens as listed.
* Instrumented test plans and runbook describing device compatibility matrix.
* Developer README with run instructions, permissions required, and security warnings.

---

## Final notes & cross-agent coordination

* **Coordinate with backend agent** before changing any endpoint path, payload shape, or auth rule. Any change requires immediate update on both sides.
* For Business API flow, the frontend **must not** attempt to call WhatsApp Business API directly — all calls go to the backend which will forward to WhatsApp Business API.
* For client automation flow, the app must poll device endpoints at a safe interval and honor backend-enforced rate limits.

---

# Citations & sources for dependency versions used above

* Spring Boot 3.5.6 (latest stable Sept 18, 2025). ([Home][1])
* Spring Boot system requirements (Java 17 baseline and Java 21 support). ([Home][6])
* Java 21 LTS release info (OpenJDK). ([openjdk.org][2])
* Ktor releases (3.3.0, Sep 12, 2025). ([GitHub][10])
* Koin 4.1 release and roadmap. ([blog.kotzilla.io][11])
* Kotlin 2.2.0 release. ([The JetBrains Blog][9])
* Jetpack Compose BOM (2025.08.00) / Compose 1.9 release notes. ([Android Developers Blog][12])
* Room 2.8.1 release. ([Android Developers][13])
* WorkManager release notes (2.10.5). ([Android Developers][14])
* kotlinx.serialization 1.9.0. ([Maven Repository][15])
* kotlinx.coroutines 1.10.2. ([Maven Repository][16])
* Apache POI 5.4.1 (XLSX parsing). ([poi.apache.org][7])
* OpenCSV 5.12.0. ([Maven Repository][17])
* libphonenumber (Java) 9.x. ([Maven Repository][8])
* MongoDB 8.0 release notes. ([MongoDB][5])

---

If you want I can now:

* Output each instruction file as downloadable `.md` files (I can create repo-ready files and show their contents), **or**
* Generate GitHub issue templates (one per milestone + tasks) for both repositories, ready to paste into GitHub.

Which would you like next?

[1]: https://spring.io/blog/2025/09/18/spring-boot-3-5-6-available-now?utm_source=chatgpt.com "Spring Boot 3.5.6 available now"
[2]: https://openjdk.org/projects/jdk/21/?utm_source=chatgpt.com "JDK 21"
[3]: https://spring.io/blog/2025/09/15/spring-security-6-4-10-and-6-5-4-released?utm_source=chatgpt.com "Spring Security 6.4.10 and 6.5.4 Released"
[4]: https://github.com/springdoc/springdoc-openapi/releases?utm_source=chatgpt.com "Releases · springdoc/springdoc-openapi"
[5]: https://www.mongodb.com/docs/manual/release-notes/8.0/?utm_source=chatgpt.com "Release Notes for MongoDB 8.0 - Database Manual"
[6]: https://docs.spring.io/spring-boot/system-requirements.html?utm_source=chatgpt.com "System Requirements :: Spring Boot"
[7]: https://poi.apache.org/download.html?utm_source=chatgpt.com "Apache POI™ - Download Release Artifacts"
[8]: https://mvnrepository.com/artifact/com.googlecode.libphonenumber/libphonenumber?utm_source=chatgpt.com "com.googlecode.libphonenumber"
[9]: https://blog.jetbrains.com/kotlin/2025/06/kotlin-2-2-0-released/?utm_source=chatgpt.com "Kotlin 2.2.0 Released"
[10]: https://github.com/ktorio/ktor/releases?utm_source=chatgpt.com "Releases · ktorio/ktor"
[11]: https://blog.kotzilla.io/koin-4.1-is-here?utm_source=chatgpt.com "Koin 4.1 is Here: Safer Configs, Smarter Scopes & Kotlin ..."
[12]: https://android-developers.googleblog.com/2025/08/whats-new-in-jetpack-compose-august-25-release.html?utm_source=chatgpt.com "What's new in the Jetpack Compose August '25 release"
[13]: https://developer.android.com/jetpack/androidx/releases/room?utm_source=chatgpt.com "Room | Jetpack"
[14]: https://developer.android.com/jetpack/androidx/releases/work?utm_source=chatgpt.com "WorkManager | Jetpack | Android Developers"
[15]: https://mvnrepository.com/artifact/org.jetbrains.kotlinx/kotlinx-serialization-json-jvm?utm_source=chatgpt.com "org.jetbrains.kotlinx » kotlinx-serialization-json-jvm"
[16]: https://mvnrepository.com/artifact/org.jetbrains.kotlinx/kotlinx-coroutines-core?utm_source=chatgpt.com "org.jetbrains.kotlinx » kotlinx-coroutines-core"
[17]: https://mvnrepository.com/artifact/com.opencsv/opencsv?utm_source=chatgpt.com "Maven Repository: com.opencsv"
[18]: https://androidstudio.googleblog.com/2025/?utm_source=chatgpt.com "Android Studio Release Updates: 2025"
