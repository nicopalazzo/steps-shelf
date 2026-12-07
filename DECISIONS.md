# Decisions

The main choices behind steps-shelf, newest last. Dates come from the Git history. Sources are `CHANGELOG.md`, commit messages and the docs. Where no reason was written down, this file says so.

## Store steps in a Claude artifact database (2026-10-16, 0.1.0)

What: the shelf is a published Claude artifact. Steps live in its `pins` collection.
Why: the README says it lets you tick steps from any device while Claude reads your progress. No other reason was written down.

## MIT licence (2026-10-16)

What: the code is under the MIT licence (`LICENSE`, added in commit 28e2ee4).
Why: no reason was recorded.

## System fonts on the shelf page (2026-12-07, 0.3.3)

What: the page uses the device's own fonts. From 0.1.0 to 0.3.2 it loaded Bricolage Grotesque, Instrument Sans and JetBrains Mono from Google Fonts.
Why: loading them sent each visitor's IP address to Google, no reason for them was recorded, and Bricolage Grotesque is on the owner's list of fonts to avoid. Approved by Nicolas Palazzo on 7 December 2026.

## Reminders through the device tool (2026-10-16, 0.1.0)

What: Claude creates reminders with the device Reminders tool, only when you ask.
Why: no reason was recorded. The plugin stores no reminder itself; the shelf only notes the time in `remindAt`.

## A private shelf per user, not one shared shelf (2026-10-16, 0.3.0)

What: until 0.3.0 the skill pointed at one shelf, owned by the maintainer. Since 0.3.0 each user gets their own private shelf, created on first use after asking.
Why: the commit says each user gets their own shelf. A shared shelf would let everyone with access read every step and the full reply behind it (see `SECURITY.md`).

## Keep the shelf link outside the skill (2026-10-16, 0.3.0)

What: the link is stored in `~/.claude/steps-shelf-url` on the user's machine. `scripts/check_repo.py` fails if a shelf link is added to the repo.
Why: each user has a different shelf, and a link in a public repo would be visible to everyone. Older commits still contain the maintainer's own link.

## Drop the word "pin" from the command (2026-10-16, 0.3.1)

What: the command is "add to the shelf", not "pin the steps". The skill ignores the word "pin".
Why: another tool uses "pin" (CHANGELOG 0.3.1). Stored data keeps the `pins` name and `p-` ids, so existing shelves keep working.

## Copy all steps, not download (2026-12-07, 0.3.2)

What: a "Copy all steps" button copies every entry as Markdown to the clipboard. If the clipboard is blocked, the text is shown selected in a box.
Why: you need a way to keep your own copy in case the artifact service is down or you remove the shelf. It copies instead of downloading because claude.ai artifacts cannot download files.
