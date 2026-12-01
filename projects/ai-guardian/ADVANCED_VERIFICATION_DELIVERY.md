# AI Guardian — Advanced Verification Delivery Plan

## Owner request
Integrate the supplied Python verification concept into the existing AI Guardian Android application. Preserve all current screens and working capabilities, especially video verification, image scanning, Gemini analysis, authentication, history, subscriptions, and the existing verification engine. Add an Advanced Verification page and an entry button inside the app.

## K-M specialist roles applied
- Software Architect: inspect current Android/Supabase architecture and keep Python as a bounded companion API rather than replacing Edge Functions.
- Android Developer: add a native Compose screen and authenticated client using the existing Supabase session.
- AI Engineer: implement optional OpenAI and xAI provider adapters; default provider mode must remain disabled to avoid unexpected usage charges.
- Security Auditor: enforce Supabase session validation, upload limits, explicit email-breach consent, secret isolation, and evidence-only verdicts.
- QA Engineer: run Python unit/API tests and the existing Android unit tests, lint, debug APK and signed release build where signing secrets exist.
- Release Engineer: verify CI artifacts; do not publish or deploy without explicit release approval.

## Implementation sequence
1. Python FastAPI foundation, MRZ/ELA/EXIF/ticket checks, email-breach opt-in, optional provider adapters, tests and container definition.
2. Native Android Advanced Verification page and authenticated multipart client.
3. Configure a Python-capable host only after confirming a $0 option and its operational limits.
4. Add provider credentials only after explicit budget approval; no API key is packaged in the APK.
5. Perform Android-to-Python authenticated end-to-end tests and regression tests for existing video/image verification.

## Non-negotiable constraints
- Work on AI Guardian main directly; no branches or pull requests.
- Do not remove or replace existing video verification.
- No paid service or recurring charge without explicit approval.
- Do not claim a document, face, image or flight ticket is authentic based solely on a heuristic, checksum or formatted identifier.
- No live provider calls unless the owner explicitly authorizes usage and the corresponding server-side key is configured.

## Current state
The Python foundation and Android page/client are committed to AI Guardian main. Python CI is being brought online and failures are being corrected. The Python service has not yet been deployed. Vercel Hobby was selected as the intended free runtime, but project creation was denied by the connected Vercel account (HTTP 403); deployment and Android-to-Python end-to-end verification remain blocked until project-creation permission or an approved alternative host is available.
