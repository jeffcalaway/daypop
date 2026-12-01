# Security Policy

## Reporting a vulnerability

Please report security issues **privately** through GitHub's [private vulnerability reporting](https://github.com/jeffcalaway/daypop/security/advisories/new) for this repository. Don't open a public issue.

Include the DayPop version (Settings → Updates & About), your macOS version, steps to reproduce, and the impact you expect. Please don't include your calendar data or tokens.

You'll get an acknowledgement within 7 days. Please give us reasonable time to release a fix before disclosing publicly.

## Supported versions

Only the latest release receives security fixes. Automatic updates keep you on it.

## Verifying downloads

- DayPop is downloaded only from this repository's [GitHub Releases](https://github.com/jeffcalaway/daypop/releases).
- Every release is signed with the same DayPop code-signing certificate. You can see it with `codesign -dv --verbose=2 /Applications/DayPop.app`.
- DayPop isn't part of Apple's paid developer program, so macOS asks you to approve the first launch (see the README's Install section).
- Before installing an update, DayPop checks that the new copy is intact and signed with the same certificate as the copy you're running. It refuses anything else.

## Scope

In scope: the DayPop app, its updater, and how it handles Google tokens and calendar data.

Out of scope: Google's services, and macOS behavior DayPop can't control, such as notifications appearing in a shared screen. That one is documented in the README.
