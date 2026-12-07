# Steps shelf

Add the steps from a Claude reply to your own Steps shelf (a published Claude artifact with a database). Tick them from any device. Claude reads your progress, helps with a stuck step and sets reminders.

Say "add to the shelf" after a reply with steps, or "what's open?" to read the shelf. Claude opens the shelf in the side panel each time.

- Repo: https://github.com/nicopalazzo/steps-shelf
- Version: 0.3.3. Licence: MIT.
- Maintainer: Nicolas Palazzo. Contact: https://nicolaspalazzo.com/en/contact

## Where your steps are stored

Your steps are stored in the database of a Claude artifact on your own claude.ai account. That is Anthropic's service. Each entry holds the step text, whether each step is ticked, the date, and the full reply the steps came from. Nothing is stored in this repo or sent to the maintainer.

Reminders need the device Reminders tool in your Claude app. Without it, the shelf works but Claude cannot set reminders.

See [SECURITY.md](SECURITY.md) for everything the plugin reaches, and [SERVICES.md](SERVICES.md) for what happens when a service is down.

## Install (Claude Code)

```bash
claude plugin marketplace add nicopalazzo/steps-shelf
claude plugin install steps-shelf@steps-shelf-marketplace
```

## Setup

The first time you say "add to the shelf", Claude sees you have no shelf yet and asks once: "Create one?" On a yes it publishes `page/shelf.html` as a new artifact on your account and saves its link in `~/.claude/steps-shelf-url` on your machine. After that it never asks again.

- Your shelf is private. Share it from the artifact's Share menu only if you want to.
- The link is never stored in this repo or in the plugin.
- It needs the Artifact tool, which the Claude desktop app has. Without it, Claude keeps your steps in the reply and sets nothing up.
- To start over with a new shelf, delete `~/.claude/steps-shelf-url`.

## Back up your steps

Press **Copy all steps** on the shelf page. It copies every entry, open and archived, as plain Markdown: the title, each step with its tick, the date and the original reply. Paste it into a note or a file. If your browser blocks the clipboard, the page shows the text in a box, already selected, so you can copy it by hand. The page shows the 200 newest entries, so the copy holds at most 200.

It copies instead of downloading a file because claude.ai artifacts cannot download files.

## Screenshots

Renders of `page/shelf.html` with made-up sample pins, not captures of a real shelf.

Tick a step, then flag the next one as stuck. Ticking a flagged step clears the flag.

<img src="docs/images/flow.gif" width="260" alt="Ticking step 2, flagging step 3 as stuck, then ticking step 3">

| Open pins, light | Open pins, dark | Archived pin |
|---|---|---|
| <img src="docs/images/phone-light.png" width="260" alt="Shelf on a phone in light mode: a workshop pin with a stuck step and a second pin owned by Sam"> | <img src="docs/images/phone-dark.png" width="260" alt="The same shelf in dark mode"> | <img src="docs/images/phone-archived.png" width="260" alt="The Archived tab with Restore and Delete buttons"> |

## What is in the repo

- `skills/steps-shelf/SKILL.md`: the skill. It reads your shelf link from `~/.claude/steps-shelf-url` and runs first-run setup when the file is missing.
- `page/shelf.html`: the source of the shelf page, to publish as a Claude artifact with the `db` capability.

Pins carry an `owner` name so each person works on their own items. The page has a name field and an "Only my pins" filter. Archived pins can be deleted.

Local test: `claude --plugin-dir <this folder>`

## Remove it

1. Copy your steps first with **Copy all steps**, if you want to keep them.
2. Uninstall the plugin:

   ```bash
   claude plugin uninstall steps-shelf@steps-shelf-marketplace
   claude plugin marketplace remove steps-shelf-marketplace
   ```

3. Delete the link file: `rm ~/.claude/steps-shelf-url`
4. Delete the shelf and all stored steps: on claude.ai, open your artifacts, find "Steps shelf", and delete it. This removes its database too and cannot be undone.

If you only uninstall the plugin, the shelf artifact and every step in it stay on your claude.ai account, and the link file stays on your machine. You can still open and tick the shelf; Claude just no longer reads it.

## Changes

- 0.3.3: the shelf page uses system fonts, so it no longer contacts Google; AGENTS.md holds the approved tools.
- 0.3.2: "Copy all steps" button; docs say where steps are stored, what the plugin reaches, how to remove it; DECISIONS.md and SERVICES.md.
- 0.3.1: the command is "add to the shelf" (not "pin the steps"). Existing shelves keep working.
- 0.3.0: each user gets their own shelf, created on first use. No shelf link in the repo.
- 0.2.2: the shelf opens every time it is read, not only after a pin.
- 0.2.1: the shelf opens after every pin.
- 0.2.0: owner on pins; name field and "Only my pins"; Delete on archived pins (the skill deletes only when asked).
- 0.1.0: first version.

Full list in [CHANGELOG.md](CHANGELOG.md). The reasons behind the main choices are in [DECISIONS.md](DECISIONS.md).
