# Contractor-ready Checklist

## Project setup & infra
- [ ] Create private Git repositories: `whatsapp-bulk-android`
- [ ] Add README with architecture summary & onboarding for each repo
- [ ] Provision environments: `dev`, `staging`, `prod` 

## Android App (Kotlin, Jetpack Compose, Koin, Ktor)
- [ ] Initialize Android project with Compose enabled
- [ ] Add dependencies: Koin, Ktor, kotlinx.serialization, WorkManager, Room, Navigation-Compose, Coroutines, libphonenumber
- [ ] Implement Auth screens (SignUp/SignIn) + secure token storage
- [ ] Implement CSV/XLSX importer with preview & column mapping (Apache POI + OpenCSV)
- [ ] Implement Contact List UI and local DB (Room)
- [ ] Implement Job Create UI (message, media picker, interval, integration choice)
- [ ] Implement ForegroundService + WorkManager send orchestration
- [ ] Implement AccessibilityService-based WhatsApp sender
- [ ] Implement Group Scraper with user confirmation
- [ ] Implement Ktor API client and SSE/WebSocket listener
- [ ] Implement MVI pattern and Koin DI modules
- [ ] Add end-to-end tests and device compatibility tests

## Security, Compliance & QA
- [ ] Add consent capture and provenance logging
- [ ] Add server-side rate-limiting and abuse detection
- [ ] Implement optional field-level encryption for phone numbers
- [ ] Create test plan, load test at expected throughput
- [ ] Create monitoring dashboards and alerts

## Release & Handover
- [ ] Create deploy runbook and rollback plan
- [ ] Handover code, infra IaC, credentials and runbooks to ops
- [ ] Prepare documentation for support and incident response
