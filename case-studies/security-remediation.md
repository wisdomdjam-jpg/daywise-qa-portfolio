# Case study: closing 8 critical security findings before launch

## Context

A deep security scan on Nov 15 found 12 issues in the Daywise app, 8 of them critical. The app was about to take real payments. I ranked the findings by what a stranger or user could actually do, agreed the fix order with the founder, and fixed them one at a time. Every fix was logged the same day with five answers: **finding, fix, test, approval, still open**.

Rules I worked to:

- Change only what the finding needs. Say what deliberately did not change.
- Enforce on the server, never trust the browser.
- Test with real accounts and devices, then confirm on the live site.
- Get approval before building, and tell the founder the same day.

---

## 1. Calendar sync endpoint open to the internet

**Finding.** The calendar sync endpoint (GET and POST) could be triggered by anyone, with no sign-in or key. Each call wiped every unbooked slot for the next 14 days and rebuilt them, and the response leaked an internal id.

**Fix.** Removed GET. POST now accepts only the scheduler's private key or a signed-in admin, both checked on the server from the verified user id. Everyone else is refused before any database or calendar call. The response returns only success and a slot count.

**Tested.** Signed-out and keyless requests refused. A normal signed-in account refused, and its role unchanged. Automated tests for the key check pass.

## 2. Nightly job broken by fix 1

**Finding.** The nightly sync job still sent only the public app key, so after fix 1 it would be refused and new free times would stop appearing.

**Fix.** Rebuilt the job with the platform's managed scheduling. It reads the scheduler key from the encrypted vault at run time, so the key never appears in the job definition. No app code changed.

**Tested.** A one-time copy of the job ran and was deleted. A keyed request refreshed 330 free slots with no booked or held slots touched. Confirmed by the next live nightly run.

**Lesson.** A security fix can break a legitimate caller. I now list every caller of an endpoint before locking it.

## 3. Users could give themselves Premium and session credits

**Finding.** Any signed-in user could, from their own browser: set their account to Premium without paying; add session credits and book real sessions; create a fake booking, cancel it, and receive a real 6-month credit.

**Fix.** Users can read their plan, credits and bookings, but only the server can change them: after a verified Stripe payment, or through an admin check. One database access-rule change plus server functions. New accounts always start Free. Existing data untouched.

**Tested.** In Stripe test mode, every step of the paid flow:

| Test | Result |
|---|---|
| Free account shows the plans | Pass |
| Premium monthly with test card | Pass: account became Premium |
| Cancel Premium in the billing portal | Pass: ends at period end |
| Buy a 5-pack of credits | Pass: 5 credits, 6-month expiry |
| Book with a credit | Pass: Premium discount shown |
| Cancel more than 24 hours out | Pass: credit returned, slot reopened |
| Settings change survives a refresh | Pass |

## 4. Booking pages never opened

**Finding.** Clicking a guide on Sessions changed the address but kept the list on screen. Nobody could book. Not a security bug, but it blocked the paid flow.

**Fix.** A routing problem: the Sessions page was acting as a layout frame for its child pages. Made it a standalone route; the address and the screen stayed the same.

**Tested.** Reproduced and verified with a temporary test user, then in a second browser (the first was serving a cached build), then on the live site.

## 5. Nightly sync stuck after any cancellation

**Finding.** The live run confirmed fix 1 worked, but it stopped partway. The sync deleted all open slots before rebuilding, and the database refused to delete a slot that a cancelled booking still referenced. Open times stopped appearing after Dec 3. Any real cancellation would cause the same failure.

**Fix.** The sync now keeps every slot a booking points to (any status) and every slot someone is checking out for, and adds new times only where none exists. One function changed. No database changes, key check untouched.

**Tested.** Confirmed by the next live run: it succeeded, and the cancelled slot was kept and stayed bookable.

## 6. Two calendars and business hours

**Request.** The founder wanted business hours first, then both of her Google Calendars respected.

**Fix.** Every day, 8:00 AM to 10:00 PM Toronto time, 20-minute sessions with a 10-minute gap (28 start times a day). A time is offered only if it and its gap are free on both calendars. If either calendar can't be read, the sync stops for the night and changes nothing (fail safe, not fail open). New slot-grid module with tests.

**Tested.** New and existing tests pass. Next live run: 276 times added, busy blocks on both calendars respected, no overlaps, no bookings changed.

## 7. Later fixes in the same series

- **Booking clash.** Two people could end up holding the same time. Fixed with a clear "This time was just taken" message and no credit used. 33 isolated tests passed.
- **Paid content.** Free users see a preview and an Upgrade button even through direct links; audio is served only through short-lived links; the free AI assistant answers from free content only. 51 isolated tests passed.
- **Server-side pricing.** The session discount is calculated on the server, so only real Premium members get it. Verified at both price points.

## Outcome

All 8 critical findings closed. The security scan reports **0 critical**. The remaining warnings are documented, ranked and scheduled with the founder.
