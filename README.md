# DsAhhh.

**You solved it once. Let's make it stick.**

A focused DSA study companion built for students who want to retain problem-solving patterns, not just accumulate solved counts.

[![Live beta](https://img.shields.io/badge/Live%20beta-DsAhhh-c8f26e?style=for-the-badge&labelColor=151817)](https://dsahhh.mohdtanzil.in/) [![Android](https://img.shields.io/badge/Android-Signed%20APK-151817?style=for-the-badge&logo=android)](https://dsahhh.mohdtanzil.in/api/v1/apk)

## The problem
Solving a problem once is not the same as being able to solve it again. DsAhhh makes the second solve deliberate, with your own notes, retrieval practice, and review reminders.

## Product
- **Private solution library:** notes, multiple approaches, code, patterns and mistakes.
- **Spaced recall:** answer-hidden revision cards and adaptive review intervals.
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
- User-owned GitHub import is designed around selected private repositories and signed webhooks, not scraping coding platforms. Live GitHub import is not enabled yet.

## Stack
| Layer | Technology |
| --- | --- |
| Web | HTML, CSS, JavaScript |
| Android | Java, native Android APIs, encrypted session handling |
| API & hosting | Cloudflare Workers |
| Database & auth | Supabase PostgreSQL, RLS, email OTP |
| Email | Resend |
| Contest feed | CLIST API |

## Beta status
Public website and signed Android APK available. Live email OTP registration, one-time welcome email and real contest data verified. Physical Android-device testing and live GitHub import setup remain pending.

This repository is a **public product showcase**. Production app source, infrastructure configuration, credentials, database and signing keys are private.

Built by [Mohd Tanzil](https://mohdtanzil.in/).
