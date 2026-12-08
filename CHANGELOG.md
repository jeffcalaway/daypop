# Changelog

What's new in each DayPop release. Versions follow [Semantic Versioning](https://semver.org).

## Unreleased

## 0.1.4 — 2026-12-08

- **Know right away when Google needs you to sign in again.** If an account's Google sign-in expires, DayPop now sends one notification and puts a small dot on its menu bar icon, so you don't have to open DayPop to find out.
- **Reconnect in one click.** Click the notification, the Reconnect button at the bottom of Today, or "Reconnect…" at the top of the menu bar icon's right-click menu. Google's sign-in opens in your browser with your account already filled in.

## 0.1.3 — 2026-12-07

- **Fullscreen reminders on every screen.** With more than one monitor, fullscreen reminders now cover all of them, so you'll see one wherever you're looking. Press Esc to close them all at once. Popup reminders still appear on just one screen.

## 0.1.2 — 2026-12-01

- **Sign in to the Calendar view.** If you were already signed in to Google in your browser, the Calendar view could show Google's product page, and its Sign in button opened your browser instead. Now DayPop shows its sign-in note there, and Sign in opens Google's sign-in page right inside DayPop.
- **Clearer Announce boxes.** Calendars you've hidden never announce, and their Announce box now shows that by being unchecked. Turn on Show to choose whether a calendar announces.

## 0.1.1 — 2026-12-01

- **No more quitting during setup on macOS Sequoia.** DayPop 0.1.0 could quit right after you clicked Get Started on macOS 15. That's fixed.
- **Google Calendar loads after sleep.** The calendar view now reloads reliably after your Mac sleeps or DayPop sits idle, and retries on its own when your Wi-Fi comes back.
- **A little more delight.** Google-colored touches throughout: a playful color strip on reminders, a four-color loading spinner, a burst of color when a meeting starts or your day is done, and a sweep around your next meeting. All of it is quick, and it turns off with Reduce Motion.
- **Reminders during meetings.** Fullscreen and popup reminders now still appear during calls and display mirroring, so you don't miss your next meeting. To keep them off a shared screen, turn off "Show fullscreen and popup announcements during calls and mirroring" in Settings and they become a generic notification, as before. Presentation Mode always keeps them private.
- **Reminders arrive when meetings start.** New installs now remind you at the start time instead of 5 minutes before. If you've already set up DayPop, your timing stays as it is. You can add earlier reminders in Settings › Announcements.
- **Pick your reminder sound.** Choose any of your Mac's alert sounds, or one of your own, in Settings › Announcements.
- **Hide the meeting status card.** Turn off "Show meeting status in Today's agenda" in Settings › General to drop the "In a meeting" and availability card from the top of Today.
- **"Presenting" means presenting.** The Presenting label now appears only when you're actually presenting, not in every meeting.
- **Diagnostics you can share.** If DayPop ever quits unexpectedly, it offers to save a diagnostics report you can attach to an issue or email. You can also save one any time from Settings. It stays on your Mac and never includes calendar events, account emails or sign-in tokens.

## 0.1.0 — 2026-11-30

The first release of DayPop: Google Calendar, right where you need it.

- **Your day in the menu bar.** The icon shows how many meetings you have left or today's date, and a small play symbol appears when a meeting is starting.
- **Your calendar, one click away.** Google Calendar and a native Today agenda live in a popover.
- **Reminders you won't miss.** Choose a fullscreen announcement, a floating popup or a notification, with one-click Join for Google Meet, Zoom, Microsoft Teams and Webex.
- **Careful while you present.** Reminders become generic or silent while you're presenting.
- **All your calendars.** Add several Google accounts, and choose which calendars to show and which ones remind you.
- **Updates that wait for you.** DayPop updates itself from GitHub and waits until you're not in a meeting.
