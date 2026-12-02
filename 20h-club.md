# 20h Club: build brief

Build me a small personal tool to track my 20-hour work week.

## What to build
- A single `index.html` (HTML, CSS and JavaScript, no build step, no external services) that I can open in my browser.
- Save data in `localStorage`, with Export and Import buttons (JSON) so I can back it up.
- Mobile-friendly, with light and dark mode.

## Features
- Weekly target: 20 hours. Weeks run Monday to Sunday, in local time.
- Progress ring showing hours left (or hours over) and hours done.
- Start / Stop clock that survives a page refresh. Stopping logs the time to the day it started. If it ran over 16h, log nothing and ask me to enter the real hours.
- Manual entry: date (default today), hours (decimals allowed, max 24), type (Work or Leave / sick), optional note. Quick buttons for 1h, 2h, 4h and 8h.
- Leave / sick hours count towards the 20.
- Day-by-day bar view, Monday to Sunday.
- Entry list for the week, with delete and a confirm step.
- Arrows to move between weeks.

## Tone of the app text
Fun, chill, firm and to the point. Examples:
- "Almost there. Don't get carried away 👀"
- "20/20. You're done, go live your life 🎉"
- "Over the line. Close the laptop. 🛑"

## Starting data
Add these once, on first run only:

| Date | Hours | Type |
|---|---|---|
| 2026-12-01 | 9 | Work |
| 2026-12-02 | 8 | Work |

Expected for the week of 30 Nov 2026: 17h done, 3h left.

## Before you finish
Test adding, deleting, the clock and a page refresh. Then tell me how to open it.
