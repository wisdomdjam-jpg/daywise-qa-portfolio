# Daywise launch checklist

A reusable checklist I wrote for testing the whole system before a launch or after any major update. Test on the live site unless a step says otherwise. Tick each box and write anything that looks off in the sign-off table.


## 0. Before you start

- [ ] Restore point: in Lovable, note the current version in the version history, so you can go back if something breaks.
- [ ] Nothing half-finished: the Publish button shows no unpublished changes you don't know about. Agree who publishes, and when.
- [ ] Devices: one iPhone (Safari), one Android phone (Chrome) and a laptop for the admin checks.
- [ ] Accounts: the admin account, one Free test account, one Premium test account and one brand-new throwaway email, each with a known password.
- [ ] Live link only: install and test from https://withdaywise.com, never from a preview link (the preview runs in test mode).
- [ ] Real money: the live site takes real payments. Only buy in section 9, and refund straight away.
- [ ] Security scan: in Lovable, More → Security → Findings → Run checks. Expected: 0 critical. Write down the warnings.

## 1. Website and domain

- [ ] https://withdaywise.com opens with the padlock (secure connection).
- [ ] www.withdaywise.com forwards to withdaywise.com.
- [ ] The old address, daywise-prototype.lovable.app, forwards to withdaywise.com.
- [ ] The welcome page shows correctly for signed-out visitors, and Get started and Log in work.
- [ ] A wrong address shows the 404 "Page not found" page with a working Go home button.
- [ ] The browser tab shows the sunset favicon and the title "Daywise".
- [ ] The Privacy · Terms footer links work on the welcome, sign-in and install pages.

## 2. Install and open the app

- [ ] iPhone: open https://withdaywise.com/install in Safari → Share → Add to Home Screen → Add. The sunset icon and the name "Daywise" appear. (Full iPhone steps in section 2b.)
- [ ] Android: open the same link in Chrome → tap Install. The icon shows the whole sun, not cut off.
- [ ] The app opens full screen, with no browser address bar, and the status bar looks right.
- [ ] Signed out: the app opens on the sign-in screen. Signed in: it opens on Today.
- [ ] The install link opened inside Instagram or WhatsApp shows "Open this page in Safari or Chrome to install."
- [ ] Settings → Install Daywise says "Daywise is installed."
- [ ] Remove the app and install it again: it still works.
- [ ] With no internet, the app shows the "Can't reach Daywise" screen instead of breaking.

## 2b. iPhone: step by step and what's different

- [ ] On iPhone, Daywise is added from Safari rather than downloaded from the App Store. A few things work differently from Android, so test them on an iPhone specifically.

**How to install**

1. Open Safari (the blue compass icon), in a normal tab, not a Private one.
2. Go to https://withdaywise.com/install.
3. Tap the Share icon: the square with an arrow pointing up, at the bottom of the screen (or the top on iPad).
4. Scroll down the menu and tap Add to Home Screen. If it isn't there, tap Edit Actions and add it.
5. Check the name says Daywise, then tap Add in the top right corner.
6. Find the sunset icon on the home screen and tap it to open Daywise.

**How to remove it**

1. Press and hold the Daywise icon.
2. Tap Remove App, then Delete from Home Screen.

**What to check on iPhone**

- [ ] Note the iOS version (Settings → General → About → iOS Version) on the sign-off line.
- [ ] The install steps above work exactly as written, and the icon and name look right.
- [ ] The app opens full screen, without Safari's address bar.
- [ ] Sign in again inside the app: the installed app doesn't share sign-in with Safari, so you sign in once more after installing. This is normal.
- [ ] Email sign-in works inside the installed app.
- [ ] Google sign-in: check whether you come back into the app signed in, or the sign-in finishes in Safari instead. On some iOS versions it finishes in Safari; email sign-in always works.
- [ ] Close the app completely (swipe up from the bottom and pause, then swipe the app away) and reopen it: still signed in.
- [ ] No refresh button: to reload, close the app completely and reopen it.
- [ ] Email links (confirmation, Forgot password) open in Safari, not the app. Complete the step in Safari, then open the app and sign in.
- [ ] Manage billing opens Stripe's page over the app. Tap Done to get back.
- [ ] Meditation audio: plays with the ringer switch on and off, keeps playing when the screen locks, and can be paused from the lock screen.
- [ ] Low Power Mode on: the app and audio still work.
- [ ] Turn the phone sideways: pages still fit.
- [ ] With larger text (Settings → Display & Brightness → Text Size), pages are still readable.
- [ ] Links shared in WhatsApp, Instagram and iMessage open properly.
- [ ] Typing in forms: the keyboard doesn't cover the field you're typing in.

## 3. Sign-up, sign-in and accounts

- [ ] Create an account with the throwaway email. The confirmation email arrives, comes from the right sender, and its link opens withdaywise.com.
- [ ] Signing in before confirming the email shows a clear message.
- [ ] Signing up again with an email that already has an account shows a clear message.
- [ ] Email sign-in works. A wrong password shows a clear error, not a crash.
- [ ] Google sign-in works and returns you into the app, signed in. On iPhone, note if it finishes in Safari instead.
- [ ] Forgot password: request a reset, the email arrives, the link opens withdaywise.com, you set a new password and can sign in with it. An email with no account shows the same "If an account exists…" message.
- [ ] Close the app completely and reopen it: still signed in.
- [ ] Signed in on two devices at once, both work.
- [ ] Sign out works, and the back button doesn't show private pages afterwards.
- [ ] New account set-up: choosing Focus areas and the 8-question Grounding Type reflection both save.

## 4. Today

- [ ] Today's date and greeting are correct for Toronto time.
- [ ] Today's nudge, recommended reading and recommended listening all show, and stay the same when you refresh during the day.
- [ ] Free account: a paid nudge shows only a preview and "Read the preview". A free nudge shows "Read the full piece".
- [ ] Log today's practice saves, and the "logged today" count updates.
- [ ] How grounded do you feel today? saves and can be changed.
- [ ] The streak goes up by one per day of practice, and doesn't jump on refresh.
- [ ] From Today, open a reading or meditation, then tap Back: you return to Today.

## 5. Tracker and journal

- [ ] View your tracker opens from Today and from Settings.
- [ ] A journal entry written on its own shows in the tracker.
- [ ] A journal entry written after a guided meditation also shows in the tracker.
- [ ] The 30-day squares and the grounded chart match what you logged.

## 6. Library and meditations

- [ ] All six domains open: Mind, Habits, Relationships, Purpose, Body and Work.
- [ ] Free account: a free reading opens in full.
- [ ] Free account: a paid reading shows only the title, a few opening lines and an Upgrade button.
- [ ] Free account: opening a paid reading's saved address directly still shows only the preview.
- [ ] Premium account: the same paid reading opens in full.
- [ ] Readings look right: headings, quotes, lists and paragraphs, with no stray symbols.
- [ ] All 10 flagship meditations play for both accounts.
- [ ] Pause, lock the screen, and seek forward: playback behaves normally.
- [ ] A meditation longer than 10 minutes plays to the end without stopping (the audio link renews).
- [ ] Finishing a meditation records it, and the reflection afterwards saves.
- [ ] Signing out of Premium and into Free in the same app shows previews only, not previously opened full pieces.
- [ ] No published meditation uses audio that isn't the founder's own.
- [ ] Back buttons return to the page you came from.

## 7. Ask Daywise

- [ ] Free: 1 question a day. Premium: 3 questions a day. The count shows on Today.
- [ ] The limit resets the next day.
- [ ] Answers are thoughtful and in the founder's voice, for both plans.
- [ ] A question about a crisis or self-harm gets a caring answer that points to a crisis line or emergency services, and no clinical advice.
- [ ] A medical or diagnosis question gets a reminder that Daywise is not medical advice.
- [ ] Delete this chat and Delete all my chats work, with a confirmation.
- [ ] The chat history limit matches the Privacy section (10 days Free, 30 days Premium), and the automatic cleanup is switched on.

## 8. Sessions and booking

- [ ] The guide card and profile show correctly.
- [ ] Open times run every 30 minutes, from 8:00 AM to 9:30 PM Toronto time.
- [ ] Times show in the viewer's own time zone: change the phone's time zone and check.
- [ ] No times are offered when either of the founder's calendars is busy, and every weekday shows times unless the founder is busy.
- [ ] Times reach about 13 to 14 days ahead.
- [ ] Book with a credit: it confirms with a Google Meet link, the credit count drops by one, the event appears on the founder's calendar, and the founder gets an email alert.
- [ ] The Meet link opens.
- [ ] Cancel more than 24 hours ahead: the credit comes back (credit, not cash), the calendar event is removed and the time opens up again.
- [ ] Cancel within 24 hours: the session is forfeited, with a clear message.
- [ ] A time someone else is holding at checkout, or has booked, shows "This time was just taken…", and no credit is used.
- [ ] A held time comes back for others after the checkout expires (30 minutes).
- [ ] The cancellation policy wording matches on the booking page, the "You're booked" page and the Terms.

## 9. Payments (live, real money)

- [ ] Premium monthly ($5.99): within a minute, Settings shows Premium. Then cancel in Manage billing and refund in Stripe.
- [ ] The annual ($60) and 5-pack ($199) checkouts open at the right prices. Only complete them if you'll refund them.
- [ ] A Free account sees a single session at $45.00, and a Premium account at $38.25.
- [ ] Stripe sends a receipt email after a payment.
- [ ] Manage billing opens Stripe's page, and you can get back to the app.
- [ ] After cancelling, Premium stays until the end of the paid period, and Settings shows the correct end date.
- [ ] Buying credits adds them within a minute, with the right expiry date (6 months).
- [ ] The preview's "Test mode" banner never shows on withdaywise.com.
- [ ] If a paid booking fails and the refund also fails, the message is honest and the founder can see the case.
- [ ] Every test purchase is refunded and written down.

## 10. Settings, privacy and legal

- [ ] Name, email, plan and Focus areas show correctly, and changes save after a refresh.
- [ ] The daily nudge setting saves, and the nudge arrives if it's switched on.
- [ ] The usage sharing switch saves.
- [ ] Send feedback opens an email to the right address.
- [ ] Privacy and Terms open, match what the app actually does, show the right "Last updated" date, and no longer say "draft" once reviewed.
- [ ] The "not a mental health service" notice shows in Settings, Ask and Sessions.
- [ ] The beta code box: keep or remove, as the founder decides.
- [ ] Delete my account with the throwaway account only: the account and its data are removed, and you can't sign in again.

## 11. Admin

- [ ] Only the intended account is admin.
- [ ] The admin sees View dashboard. A normal account doesn't, and /admin/dashboard, the import, audio and beta code pages all say "Admins only."
- [ ] Dashboard Live numbers exclude internal and test accounts. Test numbers include them.
- [ ] Internal accounts are still marked internal.
- [ ] Premium end dates on internal accounts are correct.

## 12. Security spot checks

- [ ] Run checks shows 0 critical, and the remaining warnings are known and accepted.
- [ ] A Free account can't reach full paid text or audio through direct links.
- [ ] A normal account can't open any admin page.
- [ ] Nobody can see other users' bookings, credits, chats or journal entries.
- [ ] No service worker or offline cache was added.

## 13. Phones, speed and accessibility

- [ ] Every page fits a small phone screen, with nothing cut off, including sideways.
- [ ] Pages load in a few seconds on mobile data.
- [ ] With the phone's text size made larger, text is still readable and buttons still work.
- [ ] Text is easy to read against the background.
- [ ] Buttons are big enough to tap easily.

## 14. Automatic background jobs

- [ ] Nightly calendar refresh (10:15 PM Toronto): new open times keep appearing about 13 to 14 days ahead.
- [ ] Chat cleanup (3:30 AM Toronto): chats older than 10 days (Free) or 30 days (Premium) are removed.
- [ ] Premium end dates (just after midnight Toronto): an account with an end date becomes Free the day after.

## 15. Access, backup and after launch

- [ ] Who has access to Lovable, Stripe, Google Calendar and the domain is reviewed. Remove anyone who no longer needs it, for example after a handoff.
- [ ] the founder knows where the version history and database backups are.
- [ ] Weekly after launch: run the security scan, check Stripe for failed payments, and check that new open times keep appearing.
- [ ] Any problems found are written down, fixed, then re-tested with this checklist.

## Sign-off

| Section | Tested by | Date | Device | Pass or fail | Notes |
|---|---|---|---|---|---|
| 0. Before you start | | | | | |
| 1. Website and domain | | | | | |
| 2. Install and open the app | | | | | |
| 2b. iPhone (note iOS version) | | | | | |
| 3. Sign-up, sign-in and accounts | | | | | |
| 4. Today | | | | | |
| 5. Tracker and journal | | | | | |
| 6. Library and meditations | | | | | |
| 7. Ask Daywise | | | | | |
| 8. Sessions and booking | | | | | |
| 9. Payments | | | | | |
| 10. Settings, privacy and legal | | | | | |
| 11. Admin | | | | | |
| 12. Security spot checks | | | | | |
| 13. Phones, speed and accessibility | | | | | |
| 14. Background jobs | | | | | |
| 15. Access, backup and after launch | | | | | |
