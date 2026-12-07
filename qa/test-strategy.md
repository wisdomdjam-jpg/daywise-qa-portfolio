# Test strategy

How I tested Daywise, from the first security fix to launch.

## Principles

1. **Test the risk, not the screen.** Every finding was written as "what could a user or stranger do". The test proves they no longer can.
2. **Enforce on the server, test from the outside.** Access checks were tested as a signed-out visitor, a normal user and an admin, against the server, not just the UI.
3. **Change one thing, then prove nothing else moved.** Each fix states what deliberately did not change, and regression tests cover it.
4. **Confirm on live.** A fix counts as done only when the live site or the next live scheduled run shows it working.

## Environments

| Environment | Used for | Payments |
|---|---|---|
| Preview | Building and first tests | Stripe test mode (sandbox cards) |
| Live site | Confirmation after publishing, launch checklist | Live Stripe, real card, refunded straight away |

Nothing is installed or tested from a preview link for launch: the preview runs in test mode.

## Test accounts

Admin, one Free, one Premium, and a brand-new throwaway email for sign-up and account deletion. Internal accounts are flagged so the dashboard's Live numbers exclude them.

## Layers of testing

| Layer | Examples |
|---|---|
| **Automated** | Key check on the sync endpoint; slot-grid rules (business hours, gaps, two calendars); booking clash (33 isolated tests); paid-content protection (51 isolated tests) |
| **Manual, functional** | Full paid flow in Stripe test mode: subscribe, cancel, buy credits, book, cancel and get credit back |
| **Access control** | Signed-out, keyless, normal-user and admin requests to protected endpoints and admin pages; direct links to paid content |
| **Devices** | iPhone Safari and Android Chrome: PWA install, full-screen launch, sign-in persistence, audio on lock screen, larger text, landscape |
| **Scheduled jobs** | Nightly calendar sync, chat cleanup, Premium end dates: verified by reading the results of the real run |
| **Live smoke** | Domain, HTTPS, redirects, live Stripe mode, receipts |

## Evidence and reporting

Each fix is logged the same day with **finding, fix, tested, approval, still open**. This log fed two milestone reports and the final handoff report. Known issues stay in a ranked open-items list, reviewed at every check-in.

## Debugging notes worth remembering

- A browser kept serving a cached build and made a fixed bug look unfixed. Verify in a second browser before reopening a bug.
- Locking an endpoint broke the scheduled job that called it. List every caller before tightening access.
- A "delete then rebuild" sync failed on rows still referenced by old bookings. Prefer keeping referenced rows and filling gaps.
