# Mobile web test plan

Written Nov 18, 2026. Defines how Daywise is tested in Android and iOS phone browsers before and after launch as an installable web app (PWA). Native apps come later and will get their own plan.

## Scope

**In scope**
- Sign-in: Google sign-in, email and password sign-up, and sign-in from shared links (WhatsApp, Instagram, email)
- Sign-out, staying signed in, and sign-out from all devices
- Account recovery and password entry on phones
- Navigation, layout and the bottom menu on small screens
- Content checks: Library titles, labels and audio lengths (reported as suggestions only)
- Paywall behaviour for paid readings and meditations
- Privacy features: Delete my account, Privacy Policy and Terms links
- Installing the PWA on a phone home screen

**Out of scope:** native apps, payment processing (covered later in the launch checklist), load testing, and any code change the founder hasn't approved.

## Approach

Manual and risk-based: sign-in, sign-out and anything touching user data or payment is tested first and most deeply.

| Test type | What it checks |
|---|---|
| Functional | Each core flow works on a real phone |
| Negative and edge case | Wrong passwords, empty fields, unconfirmed emails, expired sessions |
| Cross-browser and device | Same flow in Chrome, the WhatsApp in-app browser and iPhone Safari |
| Security and privacy | Personal screens hidden after sign-out, paid content locked, account deletion available |
| Retesting | A reported defect is checked again after a fix |
| Regression | Earlier passing tests re-run after any change |

## Environments

| Environment | Details |
|---|---|
| Android phone | Chrome and the WhatsApp in-app browser |
| iPhone | Safari |
| Computer | Desktop browser, to compare with the phone |
| Test accounts | One Google account (Google sign-in) and one non-Google account (email and password), removed before launch |

## Test cases

| ID | Area | Test case | Expected result | Priority |
|---|---|---|---|---|
| TC-01 | Sign-in | Google sign-in from a link opened in WhatsApp | Lands signed in on Today | High |
| TC-02 | Sign-in | Google sign-in in Chrome on a phone already signed into Google | Signs in without a password prompt | High |
| TC-03 | Sign-in | Email and password sign-up with a non-Google account | Account confirms and user can sign in | High |
| TC-04 | Sign-in | Sign-in from Instagram and email links | Same result as TC-01 | Medium |
| TC-05 | Sign-out | Sign out, then press Back | Personal screens don't reappear | High |
| TC-06 | Session | Close and reopen the app while signed in | Stays signed in until the agreed timeout | High |
| TC-07 | Session | Sign out from all devices | Every other device is signed out | High |
| TC-08 | Recovery | Forgot password on the sign-in screen | Link exists and sends a reset email | High |
| TC-09 | Usability | Type a password on a phone | Show/hide lets the user check it | Low |
| TC-10 | Layout | Bottom menu on small screens | Nothing covers the Ask or Sessions tabs | Low |
| TC-11 | Content | Meditation audio length vs its label | Lengths match | Medium |
| TC-12 | Content | Library titles in each category | No duplicates, stray symbols or typos | Low |
| TC-13 | Paywall | Open a paid reading or meditation on a Free account | Stays locked, including direct play or download | High |
| TC-14 | Privacy | Settings and footer | Delete my account, Privacy and Terms work | Medium |
| TC-15 | Install | Add the PWA to the home screen on Android and iPhone | Installs and opens like an app | High |

## Pass, fail, entry and exit

- **Pass:** actual matches expected on every browser listed, with a screenshot as evidence.
- **Fail:** any difference, logged as a defect.
- **Minor:** works, but with a usability or layout issue worth fixing.
- **Entry:** the change is published to the live app or preview, and test accounts are ready.
- **Exit for launch:** every High-priority test passes on Android and iPhone, with no open High-severity defects.

## Defect reporting

1. Record the test ID, device, browser and date.
2. Write steps to reproduce, expected result and actual result.
3. Attach a screenshot or screen recording.
4. Set severity: **High** (blocks users or exposes data), **Medium** (feature works badly), **Low** (cosmetic).
5. Report it to the founder with a proposed fix.
6. After the fix, retest, then re-run related tests as regression.
7. Close only when the retest passes. If it can't be reproduced, mark it "verify and monitor".

See the [defect report template](defect-report-template.md).

## First round of results (Android, Oct 28 to Nov 1)

9 tests run: **5 passed, 2 failed, 2 minor.** One earlier sign-out failure could not be reproduced on retest.

| Date | Test | Browser | Result | Note |
|---|---|---|---|---|
| Oct 28 | Google sign-in from WhatsApp link | Android | Pass | Signed in |
| Oct 28 | Sign-out, then Back | Android | Fail | Personal screen reappeared; not reproduced Nov 1, marked verify and monitor |
| Nov 1 | Forgot password link | Chrome | Fail | No way to recover a forgotten password |
| Nov 1 | Email/password account | Chrome | Fail | Blocked by "Email not confirmed" on phone |
| Nov 1 | Password show/hide | Chrome | Minor | No option to show the password |
| Nov 1 | Google sign-in, phone already signed in | Chrome | Pass | No password needed, so full sign-out matters on shared phones |
| Nov 1 | Sign-out retest | Chrome | Pass | Back shows no personal screens |
| Nov 1 | Bottom menu layout | Chrome | Minor | Builder badge covered the Ask and Sessions tabs |
| Nov 1 | Sign-out retest | WhatsApp browser | Pass | Back shows no personal screens |

Content checks on Nov 3 and 4: a meditation's audio length was corrected to match its 2-minute label, and Library title issues went to the founder as suggestions.

## Risks identified

- **Email users locked out.** Hotmail, Outlook, Yahoo and iCloud users couldn't get in until email confirmation was fixed. This was the biggest launch risk.
- **Shared phones.** Google sign-in needs no password, so a reliable full sign-out matters.
- **iPhone differences.** Safari can behave differently from Android Chrome, so iPhone got its own test section in the launch checklist.
- **Access control.** Early scans flagged critical access-control issues. These led to the [security remediation work](../case-studies/security-remediation.md).

## Change process

No change reaches the live app without the founder's approval.

1. Findings and proposed fixes are shared with the founder in writing.
2. An approved fix is written as a plan-mode prompt for the AI builder.
3. The builder's plan is reviewed with the founder before anything is built.
4. The fix is tested in preview, then retested on the live app.
5. Content changes are sent only as suggestions.
