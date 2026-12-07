# Daywise: QA, Security and Launch Readiness

**Wisdom Djam** · QA and Security Lead (experiential learning project) · Oct to Dec 2026

Daywise is a wellness web app for an early-stage startup in incubation. It offers daily guidance, a reading and meditation library, an AI "Ask" assistant, live 1:1 sessions booked against the founder's Google Calendar, and paid Premium plans through Stripe. It runs as an installable phone app (PWA) at [withdaywise.com](https://withdaywise.com).

I joined to take the app from prototype to launch. I tested it end to end, found and fixed its security problems, and made it safe to take real payments. This repository documents that work. The app's source code belongs to the client and is not included.

## Results

| | |
|---|---|
| **8 of 8** critical security findings closed | Deep scan on Nov 15 found 12 issues, 8 critical. Scan now reports **0 critical**. |
| **9** fixes built, tested and shipped | Each one logged with finding, fix, test evidence, approval and anything left open. |
| **Tested, not assumed** | 33 isolated tests for the booking clash fix, 51 for paid-content protection, plus manual tests on real devices and in Stripe test mode. |
| **130+ check** launch checklist | 18 sections, covering everything from install on iPhone and Android to live payments and background jobs. |
| **Live launch** | Custom domain, PWA install, live Stripe and Google sign-in moved to production. |

## What I did

- **Security remediation.** Prioritised 12 scan findings with the founder, then fixed them in order of risk: an unauthenticated endpoint that could wipe the booking calendar, users granting themselves Premium and free session credits, unprotected paid content and audio, and client-side pricing. [Read the case study →](case-studies/security-remediation.md)
- **Bug fixing.** Fixed booking pages that never opened (nobody could book), a nightly calendar sync that broke after any cancellation, and a race where two people could book the same time.
- **Feature work.** Business hours across two Google Calendars, a 30-minute slot grid with tests, server-side pricing, PWA install flow and custom domain cut-over.
- **QA and test design.** Wrote the test strategy and a reusable launch checklist, ran manual tests on real devices and in Stripe test mode, and verified fixes against live nightly runs. [Test plan →](qa/mobile-test-plan.md) · [Test strategy →](qa/test-strategy.md) · [Launch checklist →](qa/launch-checklist.md)
- **Stakeholder management.** Agreed fix order with the founder, got approval before each change, sent same-day updates, and delivered two milestone reports.

## Repository contents

| File | What it shows |
|---|---|
| [case-studies/security-remediation.md](case-studies/security-remediation.md) | Seven fixes, each with finding, fix, test evidence and outcome |
| [qa/test-strategy.md](qa/test-strategy.md) | How I tested: environments, accounts, devices, evidence |
| [qa/mobile-test-plan.md](qa/mobile-test-plan.md) | Formal test plan: scope, 15 test cases, entry and exit criteria, first-round results |
| [qa/defect-report-template.md](qa/defect-report-template.md) | The defect report format I used |
| [qa/launch-checklist.md](qa/launch-checklist.md) | The reusable pre-launch checklist I wrote |
| [timeline.md](timeline.md) | Dated record of work delivered |

## Skills demonstrated

Security testing and remediation (authentication, authorisation, row-level access) · Payment testing (Stripe test and live modes, webhooks, refunds) · Manual and automated testing · Mobile and PWA testing (iOS Safari, Android Chrome) · Scheduled jobs and calendar integration · Risk prioritisation · Technical writing for non-technical stakeholders

**Stack:** TypeScript, React, Lovable Cloud (Postgres with row-level security, server functions, scheduled jobs, encrypted secrets), Stripe, Google Calendar API, PWA
