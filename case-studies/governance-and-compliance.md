# Case study: governance, privacy and legal readiness

Security fixes make an app safe from attackers. Governance makes it trustworthy to its users and defensible for the business. Alongside testing, I ran the governance work that took Daywise from a prototype to an app that could take real payments and hold personal data.

## 1. Change governance: nothing ships without approval

Daywise is built with an AI app builder, so every change is generated code. I put a control process around it:

1. Findings and proposed fixes go to the founder **in writing**.
2. An approved fix is written as a **plan-mode** prompt, so the builder proposes before it builds.
3. The plan is reviewed with the founder **before** any code is generated.
4. The fix is tested in preview, then retested on the live site.
5. Content changes go to the founder as **suggestions only**. I never edit her writing directly.

Every change is recorded in a fix log with **finding, fix, tested, approval, still open**. When a change was approved by accident (a mistaken tap), I logged it honestly, explained why it was low risk, and told the founder the same day.

A **restore point** (version history) is noted before every launch test, and encrypted database backups were taken before major work.

**Maps to:** change management, segregation of duties, audit trail, ITGC-style controls.

## 2. Access control and least privilege

- Only one account holds the admin role. Admin pages refuse everyone else with "Admins only".
- Plans, credits and bookings are **read-only to users**. Only the server can change them, after a verified Stripe payment or an admin check.
- The scheduler's private key lives in an **encrypted vault**, read at run time, never written into job definitions or code.
- Pricing and discounts are calculated **on the server**, so they can't be changed from the browser.
- Paid audio is served only through **short-lived signed links**.
- At handoff, an **access review** removes anyone who no longer needs access to the builder, Stripe, Google Calendar or the domain.

**Maps to:** IAM, role-based access control, least privilege, secrets management, joiner-mover-leaver reviews.

## 3. Privacy and data retention

- **Retention limits** on AI chat history, set by plan: 10 days for Free, 30 days for Premium, removed by a scheduled nightly cleanup.
- I flagged a gap: the Privacy Policy already promised the cleanup, but the job wasn't switched on yet. It went on the pre-launch list, because **the policy must match what the system actually does**.
- Users can **delete a single chat, all chats, or their whole account**. Deletion is tested with a throwaway account to confirm the data is gone and sign-in no longer works.
- Users can't see each other's bookings, credits, chats or journal entries. This is checked in every security pass.
- Usage sharing is an explicit, saved setting.
- Analytics on the admin dashboard separate **Live** from **Test** numbers, and internal accounts are flagged so test activity never pollutes business data.

**Maps to:** data governance, data minimisation, retention schedules, right to erasure, privacy by design (PIPEDA and GDPR principles).

## 4. Legal pages and consumer protection

- Privacy Policy and Terms were rewritten, and I checked that they **match the app's real behaviour**: retention periods, cancellation rules and refunds.
- The legal pages are labelled "Draft for legal review" until reviewed. Removing the label is a launch gate.
- **Cancellation wording made consistent everywhere.** The booking page said "credit, not cash", but the confirmation page promised "a full refund". After the founder decided on credit, I aligned all pages with the Terms word for word, and confirmed the system behaves that way.
- An honest error message for the rare case where a payment succeeds, the booking fails and the refund also fails. The founder can see the case and act.
- Every live test purchase is refunded immediately and recorded.

**Maps to:** regulatory and consumer-protection compliance, policy-to-control alignment.

## 5. AI safety and duty of care

Daywise includes an AI assistant that answers in the founder's voice. I tested it against safety rules:

- A question about **crisis or self-harm** must get a caring answer that points to a crisis line or emergency services, with **no clinical advice**.
- A medical or diagnosis question must get a reminder that Daywise is **not medical advice**.
- A "not a mental health service" notice must appear in Settings, Ask and Sessions.
- Daily question limits are set by plan, and Free answers draw on free content only, so the AI can't leak paid material.
- I raised **prompt injection** through chat history as a known risk and ranked it for remediation.

**Maps to:** responsible AI, AI risk assessment, content safety testing.

## 6. Content rights and integrity

- Reviewed all six Library areas and sent changes as suggestions. The founder adopted them, including a **safety line** on a sensitive relationship-violence piece.
- Found two meditations that used audio not recorded by the founder. They were **unpublished, not deleted**, to protect intellectual property while keeping a record.
- Checked that audio lengths match their labels, and fixed one that didn't.

**Maps to:** intellectual property risk, content governance.

## 7. Risk management

- Security findings were **ranked by real-world impact** with the founder, then fixed in that order.
- Open items stay on a living register with owner, status and due date, reviewed at every check-in.
- Remaining warnings are documented and scheduled: closed before launch where possible, otherwise soon after.
- **Fail-safe design:** if either Google Calendar can't be read, the nightly sync changes nothing, rather than offering times the founder isn't free.
- An ongoing weekly routine after launch: security scan, Stripe failed payments, and a check that new booking times keep appearing.

**Maps to:** risk register, risk-based prioritisation, continuous monitoring.
