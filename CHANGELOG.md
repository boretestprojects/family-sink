# Changelog

## 0.1.4

- Load the Home Assistant time zone without blocking the event loop when importing history or recording a brush. Recording follows changes to the configured time zone.
- Add regression tests for event-loop time zone loading, recorded timestamps, history import and daylight saving time.

## 0.1.3

Release metadata for the Home Assistant community catalogue. The integration, game rules and panel are unchanged from 0.1.2.

- Add the My Home Assistant badge for opening Family Sink in HACS or the Marketplace.
- Declare the `http` dependency in the integration manifest and run the frontend checks on Ubuntu 24.04.

## 0.1.2

First version prepared for the Home Assistant community. See the [release notes](docs/RELEASE_NOTES.md).

- Enlarge the live brushing badge and keep its gentle pulse and two-second icon rotation inside the panel, including under reduced motion.
- Slightly soften the participant-colored glow beneath each card.

## 0.1.1

- Restore local Manrope typography and the original glass cards, header and timeline styling.
- Enlarge profile photos inside the progress ring and move profile colors into a soft glow beneath each card.
- Restore the larger live brushing badge with a gentle pulse, a slower activity icon and smooth progress updates.

## 0.1.0

- Package the Family Sink dashboard as a Home Assistant sidebar panel with bundled JavaScript, CSS and fonts.
- Discover devices and entities from the official Oral-B integration. Record from independent brushes with the original 30-second pause and 20-second minimum.
- Add persistent household profiles, assignments, scoring settings, authenticated avatars and legacy history transfer.
- Retain the scoring rules, glass-style dashboard, timelines, progress, summaries and three display languages.
- Use the Home Assistant time zone for gameplay across all clients. Add access to older history beyond the original seven visible dates.
