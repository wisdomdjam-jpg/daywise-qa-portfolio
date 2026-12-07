# Daywise: Security, QA and Governance Case Study

![Role](https://img.shields.io/badge/Role-Security%20%26%20Data%20Privacy%20Review-1f6feb) ![Critical findings](https://img.shields.io/badge/Critical%20findings-8%2F8%20closed-2ea043) ![Status](https://img.shields.io/badge/App-Live%20%26%20launch--ready-2ea043) ![Period](https://img.shields.io/badge/Period-Oct%E2%80%93Dec%202026-6e7781)

**Wisdom Kwame Djam** · MPS Informatics (Information Security Management), Northeastern University · Toronto
**Security & Data Privacy Review**, Wisdomway Impact (Daywise) · Contract, part-time · Oct 2026 to present
[LinkedIn](https://www.linkedin.com/in/wisdom-djam-680711266) · [GitHub](https://github.com/wisdomdjam-jpg)

> Took a startup's wellness app from prototype to a live, launch-ready product in six weeks: found and closed every critical security issue, built the test process, and put privacy, legal and change-control governance in place before launch.

## Summary

[Daywise](https://withdaywise.com) is a wellness app from a Toronto startup in incubation. It combines daily guidance, a reading and meditation library, an AI assistant, 1:1 sessions booked against the founder's Google Calendar, and Premium plans through Stripe. It installs on phones as a progressive web app.

I work on contract with Wisdomway Impact, leading the **security and data privacy review** of Daywise and working directly with the founder. I owned testing, security remediation, launch readiness and the governance around every change. This repository documents that work. The application source code belongs to the client and is not included; the founder approved this case study.

**The situation:** a working prototype about to take real payments, with a security scan showing 12 issues, 8 of them critical, including users being able to give themselves paid plans for free.

**What I did:** ranked every risk with the founder, fixed issues in order of impact under a written approval process, tested each fix on real devices and live systems, and wrote the test plan, launch checklist and governance controls the business now runs on.

**The outcome:** 0 critical findings, live payments set up, a custom domain, an installable phone app, and a repeatable process the founder can use after I hand off.

## Results

| | |
|---|---|
| **8 of 8** critical security findings closed | Deep scan on Nov 15 found 12 issues, 8 critical. Scan now reports **0 critical**. |
| **11** changes built, tested and shipped | Each one logged with finding, fix, test evidence, approval and anything left open. |
| **Tested, not assumed** | 33 isolated tests for the booking clash fix, 51 for paid-content protection, plus manual tests on real devices and in Stripe test mode. |
| **130+ check** launch checklist | 18 sections, covering everything from install on iPhone and Android to live payments and background jobs. |
| **Live and launch-ready** | Custom domain, installable phone app, live Stripe and Google sign-in moved to production. |

## What I did

- **Security remediation.** Prioritised 12 scan findings with the founder, then fixed them in order of risk: an unauthenticated endpoint that could wipe the booking calendar, users granting themselves Premium and free session credits, unprotected paid content and audio, and client-side pricing. [Read the case study →](case-studies/security-remediation.md)
- **Bug fixing.** Fixed booking pages that never opened (nobody could book), a nightly calendar sync that broke after any cancellation, and a race where two people could book the same time.
- **Feature work.** Business hours across two Google Calendars, a 30-minute slot grid with tests, server-side pricing, PWA install flow and custom domain cut-over.
- **QA and test design.** Wrote the test strategy and a reusable launch checklist, ran manual tests on real devices and in Stripe test mode, and verified fixes against live nightly runs. [Test plan →](qa/mobile-test-plan.md) · [Test strategy →](qa/test-strategy.md) · [Launch checklist →](qa/launch-checklist.md)
- **Information governance, privacy and legal readiness.** Classified the app's information, set and enforced retention, ran an approval process for every change, tested deletion end to end, aligned the Privacy Policy and Terms with what the app really does, tested the AI assistant's crisis and medical-advice safety rules, and protected content rights. [Read the case study →](case-studies/governance-and-compliance.md)
- **Stakeholder management.** Agreed fix order with the founder, got approval before each change, sent same-day updates, and delivered two milestone reports.

## Repository contents

| File | What it shows |
|---|---|
| [case-studies/security-remediation.md](case-studies/security-remediation.md) | Seven fixes, each with finding, fix, test evidence and outcome |
| [qa/test-strategy.md](qa/test-strategy.md) | How I tested: environments, accounts, devices, evidence |
| [case-studies/governance-and-compliance.md](case-studies/governance-and-compliance.md) | Information lifecycle, records, change control, access control, privacy and retention, legal pages, AI safety, risk management |
| [qa/mobile-test-plan.md](qa/mobile-test-plan.md) | Formal test plan: scope, 15 test cases, entry and exit criteria, first-round results |
| [qa/defect-report-template.md](qa/defect-report-template.md) | The defect report format I used |
| [qa/launch-checklist.md](qa/launch-checklist.md) | The reusable pre-launch checklist I wrote |
| [timeline.md](timeline.md) | Dated record of work delivered |

## How this maps to the roles I'm pursuing

| Area | Evidence in this project |
|---|---|
| **QA and testing** | Formal test plan with 15 cases and exit criteria, 130+ check launch checklist, defect lifecycle, regression, real-device iOS and Android testing, payment testing in test and live modes |
| **Cybersecurity** | Closed 8/8 critical findings: unauthenticated endpoint, privilege escalation, broken access control, client-side pricing, unprotected paid content |
| **IAM** | Single admin, role checks on the server from the verified user, least privilege, secrets in a vault, access review at handoff |
| **Information governance** | Managed information across its lifecycle: classification by sensitivity, retention schedule (10 and 30 days) enforced by a scheduled job, tested deletion, unpublish-not-delete for disputed content, audit trail for every change |
| **Privacy** | Privacy Policy aligned with real system behaviour, user data isolation, deletion rights, privacy by design (PIPEDA, FIPPA and GDPR principles) |
| **Risk and compliance** | Risk-ranked fix order, living risk register, policy-to-control alignment, legal review gate, audit-ready change log |
| **Data and analytics** | Separated Live and Test metrics on the admin dashboard, flagged internal accounts so business numbers stay clean, verified scheduled data jobs by reconciling their output (slot counts, retention cleanup, plan expiries) |
| **Responsible AI** | Crisis and medical-advice safety tests, prompt-injection risk logged, paid-content leakage blocked |

## Skills demonstrated

Security testing and remediation (authentication, authorisation, row-level access) · Payment testing (Stripe test and live modes, webhooks, refunds) · Manual and automated testing · Mobile and PWA testing (iOS Safari, Android Chrome) · Scheduled jobs and calendar integration · Risk prioritisation · Technical writing for non-technical stakeholders

**Stack:** TypeScript, React, Lovable Cloud (Postgres with row-level security, server functions, scheduled jobs, encrypted secrets), Stripe, Google Calendar API, PWA

## Contact

Open to **Winter 2027 co-op** roles in QA, cybersecurity, IAM, information and data governance, privacy, and risk and compliance.
[LinkedIn](https://www.linkedin.com/in/wisdom-djam-680711266) · [GitHub](https://github.com/wisdomdjam-jpg)
