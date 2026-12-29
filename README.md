# DsAhhh.

**You solved it once. Let's make it stick.**

A focused DSA study companion built for students who want to retain problem-solving patterns, not just accumulate solved counts.

[![Public v1.0](https://img.shields.io/badge/Public%20v1.0-DsAhhh-c8f26e?style=for-the-badge&labelColor=151817)](https://dsahhh.mohdtanzil.in/) [![Android](https://img.shields.io/badge/Android-Signed%20APK-151817?style=for-the-badge&logo=android)](https://dsahhh.mohdtanzil.in/releases/DsAhhh-1.0.0.apk)

## The problem
Solving a problem once is not the same as being able to solve it again. DsAhhh makes the second solve deliberate, with your own notes, retrieval practice, and review reminders.

## Product
- **Private solution library:** notes, multiple approaches, code, patterns and mistakes.
- **Spaced recall:** answer-hidden revision cards, configurable recall blocks, a thinking timer, separate hints and adaptive review intervals.
- **GitHub import:** connect a repository you personally own and select, preview source files before importing, and optionally sync future eligible changes. The GitHub App is read-only.
- **Wallpaper Studio:** personalized hint, pattern or code previews for Android home and lock screens.
- **Contest planner:** live CLIST feed, saved platform preferences and contest alarms.
- **Daily interview questions:** curated monthly question batches, with no generative AI dependency.
- **Native Android:** offline-first notes, queued synchronization, review cards, widgets and wallpaper controls.
- **Account control:** email OTP, data export and deletion, plus an owner console with MFA and aggregate metrics.

## Architecture

```mermaid
flowchart LR
    W[Responsive web app] --> API[Cloudflare Worker API]
    A[Native Android app] --> API
    A --> L[Local offline storage and outbox]
    API --> AUTH[Supabase Auth: OTP]
    API --> DB[(PostgreSQL: RLS and atomic RPCs)]
    API --> C[CLIST contest cache]
    API --> G[GitHub App: selected read-only repositories]
    AUTH --> SMTP[Resend SMTP]
    DB --> E[Durable welcome-email outbox]
    API --> E
    E --> R[Resend email API]
```

### Engineering decisions
- Shared versioned REST interface; server-validated identity and per-user row-level security.
- Versioned note writes, atomic review updates and idempotency receipts prevent duplicate edits.
- Android synchronizes an ordered offline outbox; conflicts are surfaced instead of silently overwriting notes.
- The one-time welcome email uses durable leasing, bounded retries and provider idempotency.
- Contest data is fetched using an authorized API; stale data does not trigger new alarms.
- User-owned GitHub import uses selected private repositories, read-only permissions, signed webhooks and source deduplication, not scraping coding platforms. The production GitHub App is configured; scoped installation on an isolated synthetic repository was verified.

## Stack
| Layer | Technology |
| --- | --- |
| Web | HTML, CSS, JavaScript |
| Android | Java, native Android APIs, encrypted session handling |
| API & hosting | Cloudflare Workers |
| Database & auth | Supabase PostgreSQL, RLS, email OTP |
| Email | Resend |
| Contest feed | CLIST API |
| GitHub | Read-only GitHub App and signed webhooks |

## Public v1.0 status
The public website and signed Android 1.0.0 APK are live. Live email OTP registration, one-time welcome email and real contest data have been verified. The Android 34 emulator verified updating the app and applying a wallpaper. Physical Android-device testing and the final end-to-end GitHub solution import check remain pending.

This repository is a **public product showcase**. Production app source, infrastructure configuration, credentials, database and signing keys are private.

Built by [Mohd Tanzil](https://mohdtanzil.in/).
