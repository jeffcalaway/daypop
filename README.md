<img src="assets/branding/daypop-banner.png" width="100%" alt="DayPop banner: the DayPop icon beside the headline &quot;Your day. One click away.&quot; and the tagline &quot;Google Calendar in your Mac's menu bar. See what's next, join meetings, and stay on time.&quot;, with the Today agenda and a meeting announcement shown on demo data">

<div align="center">

# DayPop

**Google Calendar, right where you need it.**

DayPop puts your calendar in the macOS menu bar, keeps upcoming meetings in view, and reminds you when it's time to join.

### [⬇︎ Download DayPop for Mac](https://github.com/jeffcalaway/daypop/releases/latest)

Requires macOS 15 Sequoia or later · Apple silicon & Intel · Free

<img src="assets/screenshots/agenda-light.png" width="380" alt="DayPop's Today agenda: back-to-back status, the meeting in progress with a Join button, and upcoming meetings">
&nbsp;
<img src="assets/screenshots/agenda-dark.png" width="380" alt="The same agenda in dark mode">

</div>

---

## Highlights

- **Your day at a glance.** The menu bar icon shows how many meetings you have left today, or today's date.
- **Your calendar, one click away.** Google Calendar and a native Today agenda live in a popover.
- **Reminders you won't miss.** A fullscreen announcement, a floating popup or a quiet notification, when each meeting starts by default.
- **One-click Join** for Google Meet, Zoom, Microsoft Teams and Webex.
- **Careful while you present.** DayPop keeps meeting details off your screen when it can tell you're presenting, and Presentation Mode makes sure of it.
- **Private by design.** Read-only access, no DayPop server, no analytics.

## Contents

[Install](#install) · [Set up](#set-up-google-calendar) · [Menu bar](#the-menu-bar-icon) · [Popover](#the-calendar-popover) · [Calendars](#choosing-calendars) · [Announcements](#announcements) · [Presenting](#presentation-safety) · [Shortcuts](#keyboard-shortcuts) · [Launch at login](#launch-at-login) · [Updates](#updates) · [Privacy](#privacy) · [FAQ](#faq) · [Troubleshooting](#troubleshooting) · [Support](#support) · [License](#license)

## Install

1. Download the latest DayPop DMG from [github.com/jeffcalaway/daypop/releases/latest](https://github.com/jeffcalaway/daypop/releases/latest). It's the `.dmg` file under **Assets**.
2. Open the DMG.
3. Drag **DayPop** onto **Applications**.
4. Open DayPop from Applications.

### The first time you open DayPop

The first time, macOS says **"DayPop" Not Opened** and that Apple could not verify it is free of malware. That's because DayPop isn't part of Apple's paid developer program, not because anything is wrong with it. To open it:

1. Click **Done**. Don't click **Move to Trash**.
2. Open **System Settings › Privacy & Security**.
3. Scroll to the **Security** section, find **"DayPop" was blocked to protect your Mac**, and click **Open Anyway**.
4. Enter your password or use Touch ID, then click **Open**.

You only do this once. Updates that DayPop installs itself open normally.

DayPop lives in the menu bar and has no Dock icon. The welcome guide opens on first launch.

## Set up Google Calendar

1. In the welcome guide, or in **Settings → Accounts & Calendars**, click **Connect Google Account…**
2. Your browser opens Google's sign-in page. Choose your account and allow **read-only** calendar access.
3. Return to DayPop. Your calendars appear right away. Add as many accounts as you like, such as work and personal.

<img src="assets/screenshots/settings-accountscalendars-light.png" width="560" alt="Accounts & Calendars settings with two accounts and per-calendar Show and Announce checkboxes (demo data)">

The **Google Calendar** view in the popover is Google's own website with its own sign-in, kept separate from your browser. If Google won't allow sign-in there for your account, DayPop shows **Open in Browser** and the Today agenda keeps working.

### "Google hasn't verified this app"

Before the permission screen, Google warns that **Google hasn't verified this app**. That's because DayPop hasn't gone through Google's app verification, not because anything is wrong with it. DayPop still gets only the read-only access listed under [Privacy](#privacy). To continue:

1. Click **Advanced** in the bottom-left corner of the warning. Don't click **Back to safety**.
2. Click **Go to DayPop (unsafe)**.
3. On the next screen, tick both calendar boxes and click **Continue**.

You may see this warning again when you connect another account or click **Reconnect**.

## The menu bar icon

<img src="assets/screenshots/menubar-icons-light.png" width="330" alt="Menu bar icons: 3 meetings left, a highlighted 2 when a meeting is starting, the date 30 with a waiting-reminder dot, and 99+">
<img src="assets/screenshots/menubar-icons-dark.png" width="330" alt="The same icons on a dark menu bar">

- **Meetings remaining** (default) counts meetings still to start today. **Day of the month** shows today's date instead. You can switch in **Settings → Menu Bar** or the right-click menu.
- The icon **fills in** when a meeting is about to start or in progress. A small **dot** means reminders were held while you were presenting.
- It's a native template icon, so it follows light and dark menu bars and tinted wallpapers automatically.
- You can add text next to it: time until the next meeting, the next meeting's title, or your availability. Titles are hidden automatically while you're presenting.

**Left click** opens DayPop. **Right click** (or Control-click) opens a menu with these items:
- Open DayPop
- Calendar View
- Calendars
- Menu Bar Display
- Pause Announcements
- Presentation Mode
- Refresh Calendars
- Settings…
- Check for Updates…
- About DayPop
- Quit DayPop

<!-- MISSING SCREENSHOT: live menu bar with the right-click menu open. Capture with a signed build: Scripts/render-screenshots.sh can't draw the real menu bar. -->

## The calendar popover

- **Calendar** shows Google Calendar itself (⌘1). **Today** is DayPop's native agenda (⌘2).
- Today shows what's happening now, with a progress bar, then what's up next with Join buttons, and an availability summary such as "Back-to-back until 2:55 PM" or "Available for 45 min". To hide that summary, turn off **Show meeting status in Today's agenda** in **Settings → General**.
- Click an event for details, a copy-link option, and a link to open it in Google Calendar.
- Drag the corner to resize; each view remembers its size. Pin the popover to keep it open while you work.

<!-- MISSING SCREENSHOT: the Google Calendar (web) view. It needs a real Google sign-in, which hasn't been verified yet. -->

## Choosing calendars

Choose calendars in **Settings → Accounts & Calendars**, from **Calendars** in the right-click menu, or with the filter button in the agenda. Each calendar has two switches:
- **Show** puts it in the agenda and the meeting count.
- **Announce** makes DayPop remind you about it.

These choices affect DayPop only. Your Google Calendar settings never change.

DayPop also decides what counts as a meeting. Accepted events with other guests or a video link count. Declined events, all-day events, Focus Time and Out of Office don't. You can change this per event type in **Settings → Announcements → Event types**.

## Announcements

<img src="assets/screenshots/announcement-fullscreen-light.png" width="560" alt="Fullscreen announcement: Design Review starting in 5:12 with Join Meeting, Snooze, View Event and Dismiss (demo data)">

<img src="assets/screenshots/announcement-popup-dark.png" width="430" alt="Floating popup announcement in dark mode (demo data)">

| Style | Best for |
| --- | --- |
| **Fullscreen** (default) | Never missing a meeting. It covers your current screen, even over fullscreen apps. |
| **Floating popup** | A gentler nudge in the top-right corner that never takes your keyboard focus. |
| **Notification** | A standard macOS notification with Join and Snooze buttons. |

- Timing: when it starts (default), or 1, 5, 10, 15 or a custom number of minutes before. Turn on several times for extra reminders.
- **Join**, **Snooze** (1 minute, 5 minutes, or until it starts), **View** or **Dismiss** (Esc). Joining stops any remaining reminders for that event.
- If several events are due together, they share one announcement.
- Choose the sound in **Settings → Announcements**: any of your Mac's alert sounds, or your own sound added to the Sounds folder in your Library.
- After sleep, DayPop shows at most one reminder per event, and none for events that have already ended.
- Pause announcements for an hour or the rest of the day from the right-click menu.
- Try each style with **Preview** in **Settings → Announcements**.

<!-- MISSING SCREENSHOT: native notification banner. It needs notification permission in a live session. -->

## Presentation safety

DayPop tries hard not to put meeting details on a screen you're sharing.

- **Automatic checks** watch for **display mirroring** (projectors, AirPlay mirroring) and for **active calls** (any app using a microphone).
- **Presentation Mode** can be turned on for 30 minutes, an hour, or until you turn it off. Use the right-click menu, Settings, or a keyboard shortcut.

While DayPop thinks you're presenting:
- meeting titles disappear from the menu bar
- DayPop never opens links on its own

During a detected call or mirroring, reminders still appear in your usual fullscreen or popup style, so you don't miss your next meeting. If you'd rather keep them off a shared screen, turn off **Show fullscreen and popup announcements during calls and mirroring** in Settings. Reminders then become a generic notification ("An upcoming event needs your attention"). In **Presentation Mode**, reminders are always a generic notification, and DayPop never steals focus.

**Strict silent mode** goes further and shows nothing at all. It holds reminders (the icon shows a dot) and brings them back when you're done.

<img src="assets/screenshots/settings-privacypresentation-light.png" width="560" alt="Privacy & Presentation settings with presentation status, Presentation Mode buttons and detection options">

> **Honest limits.** macOS doesn't let apps detect when another app is sharing or recording your screen. DayPop can't see a Zoom share by itself; it sees the call. Notifications can also appear in a shared screen. When it really matters, turn on Presentation Mode, and strict silent mode if you want nothing to appear.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| ⌃⌥⌘D | Show or hide DayPop (changeable) |
| _Not set_ | Join next meeting |
| _Not set_ | Toggle Presentation Mode |
| ⌘1 / ⌘2 | Calendar / Today (in the popover) |
| ⌘R | Refresh |
| ⌘, | Settings |
| Esc | Close the popover or dismiss an announcement |

Set shortcuts in **Settings → General**. They work from any app and must include ⌘, ⌃ or ⌥.

<img src="assets/screenshots/settings-general-light.png" width="560" alt="General settings: launch at login, popover options, sync interval and keyboard shortcuts">

## Launch at login

Turn on **Launch DayPop at login** in the welcome guide or **Settings → General**. At login, DayPop starts quietly in the menu bar without opening any windows. The switch always shows the real system setting. If macOS asks you to approve it, use **Open Login Items**, or go to **System Settings → General → Login Items**.

## Updates

DayPop keeps itself up to date and tries not to interrupt you while doing it.

- **Automatically check for updates** and **Automatically download and install updates** are on by default. You can change both in **Settings → Updates & About**.
- DayPop checks this repository's [latest release](https://github.com/jeffcalaway/daypop/releases/latest) shortly after it starts and every 6 hours.
- Before installing, DayPop checks that the update is signed by the same developer as the copy you're running. An update that fails that check is never installed.
- DayPop can only update itself in a folder it can write to, such as Applications. If you run it straight from the DMG, it asks you to move it to Applications first.
- DayPop **waits to restart** while any of these is true:
  - you're in a meeting, or one starts within 5 minutes
  - you're presenting
  - an announcement is on screen
  - you're using DayPop, signing in, or in the welcome guide
- Once it's clear, DayPop installs and relaunches in a moment. If an update has waited more than a day, it no longer waits for meetings, but it still never interrupts a presentation.
- **Restart to Update** in **Settings → Updates & About** installs a waiting update right away. Quitting DayPop installs it too.
- To update manually only, turn off **Automatically download and install updates** and use **Check for Updates…** in the right-click menu.
- Your version number is in **Settings → Updates & About** and **About DayPop**.

<img src="assets/screenshots/settings-updatesabout-light.png" width="560" alt="Updates & About settings in a development build">

<!-- MISSING SCREENSHOT: update settings and the "DayPop x.y.z is available" alert from a build signed with the release identity. -->

## Privacy

- DayPop asks Google for **read-only** access to your calendar list and events, plus your email address to label the account.
- Data goes only between your Mac and Google. **There's no DayPop server, no analytics and no tracking.**
- Sign-in tokens are stored in your Keychain. Today's and tomorrow's events are cached on your Mac so the agenda works offline. Event descriptions and guest lists are never stored.
- **Disconnect** an account to revoke access and delete its data from your Mac.

Read the full [Privacy Policy](PRIVACY.md).

## FAQ

**Is DayPop free?**
Yes. It's free to use, but it's not open source. See the [license](LICENSE.md).

**Does DayPop work with Apple Calendar, Outlook or iCloud calendars?**
No. DayPop is built for Google Calendar, including Google Workspace.

**Can DayPop change my calendar?**
No. It only has read-only access.

**Why do I sign in twice?**
The Google Calendar view is Google's website with its own sign-in. The agenda, reminders and menu bar use Google's Calendar API, which you authorize separately.

**Why does the Google Calendar view say Google blocked sign-in?**
Google restricts sign-in inside apps for some accounts. Use **Open in Browser**. Everything else in DayPop keeps working.

**Does DayPop join meetings automatically?**
Never. Joining always takes a click or your shortcut.

**Does DayPop work with Focus modes?**
DayPop's notifications follow your Focus settings. Fullscreen and popup announcements are DayPop windows, so pause announcements or use Presentation Mode when you need quiet.

## Troubleshooting

| Problem | Try this |
| --- | --- |
| No reminders | Check **Settings → Announcements**, make sure the calendar's **Announce** box is on, and check that announcements aren't paused. For notifications, allow DayPop in **System Settings → Notifications**. |
| Google says "Google hasn't verified this app" | Click **Advanced**, then **Go to DayPop (unsafe)**. See [why](#google-hasnt-verified-this-app). |
| An account says "Reconnect" | Google access expired or was revoked. Click **Reconnect**. |
| Events look out of date | Click refresh (⌘R) in the popover. The footer shows when DayPop last synced, or that it's offline. |
| Shortcut says "Unavailable" | Another app uses that combination. Record a different one. |
| Launch at login won't stay on | Approve DayPop in **System Settings → General → Login Items**. |
| "Check for Updates" fails | Check your connection and try again later. Your current version keeps working. If it keeps failing, download the latest release manually. |
| The icon is missing | macOS hides menu bar items when space runs out. Close other menu bar apps, or hold ⌘ and drag icons to rearrange them. |

## Support

- Questions and bugs: [open an issue](https://github.com/jeffcalaway/daypop/issues/new/choose). Please leave out private calendar details.
- Security reports: see [SECURITY.md](SECURITY.md).
- What's new: [CHANGELOG.md](CHANGELOG.md).

## License

DayPop is free to use but is **proprietary software**. It is not open source. © 2026 Jeff Calaway. All rights reserved. See the [End-User License Agreement](LICENSE.md), [Terms of Use](TERMS.md) and [Third-Party Notices](THIRD_PARTY_NOTICES.md).

Google Calendar is a trademark of Google LLC. DayPop is not affiliated with Google.

<sub>Screenshots are rendered from DayPop's real interface using its built-in demo mode, which shows synthetic events and accounts.</sub>
