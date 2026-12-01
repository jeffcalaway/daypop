# DayPop Privacy Policy

> **DRAFT. Requires owner and legal review before public release.**

_Last updated: 2026-11-30_

DayPop is built to keep your calendar on your Mac. **There is no DayPop server, no account with us, no analytics, no tracking and no advertising.**

## What DayPop accesses

When you connect a Google account, DayPop asks Google for **read-only** access:

| Permission | Why |
| --- | --- |
| Your email address (`openid`, `email`) | To label the account in DayPop |
| See your calendar list (`calendar.calendarlist.readonly`) | To let you choose which calendars to show |
| View events on your calendars (`calendar.events.readonly`) | To show today's agenda, count meetings and remind you |

DayPop can't create, change or delete anything in your Google account.

## Where your data goes

- **Your Mac and Google only.** DayPop talks directly to Google's servers over HTTPS. Calendar data is never sent to the developer or any other party.
- **Tokens:** sign-in tokens are stored in your macOS Keychain, on this device only. Short-lived access tokens are kept in memory.
- **Cache:** for offline use, DayPop keeps today's and tomorrow's events (titles, times, locations, organizer names, calendar names, meeting links and your response) in a file only your user account can read: `~/Library/Application Support/DayPop`. Event descriptions are read once to find meeting links and are not stored. Guest lists are not stored.
- **Google Calendar view:** the embedded Google Calendar website has its own sign-in, stored in a separate website data store inside DayPop. Google's privacy policy applies to what you do there.
- **Updates:** to check for updates, DayPop asks GitHub's public API for the latest DayPop release. When there's an update, it downloads it from GitHub. These requests reveal your IP address and DayPop version to GitHub, as any download would. No calendar data is included.

## Your controls

- **Disconnect an account** (Settings → Accounts & Calendars): revokes DayPop's access at Google and deletes that account's tokens and cached events from your Mac.
- **Clear the local cache** (Settings → Privacy & Presentation).
- **Sign out of the Google Calendar view** (Settings → Accounts & Calendars).
- You can also remove DayPop's access at <https://myaccount.google.com/permissions>.

## Google API Services User Data Policy

DayPop's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Children

DayPop is not directed to children under 13.

## Changes and contact

Changes to this policy will be posted in this repository. Questions: <https://github.com/jeffcalaway/daypop/issues>.
