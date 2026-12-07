# Security and privacy

The steps shelf stores your steps, including the full reply each one came from, in the database of a Claude artifact on your own claude.ai account. A privacy problem matters as much as a security one.

Maintainer: Nicolas Palazzo. Contact: https://nicolaspalazzo.com/en/contact

## Reporting a problem

- Open an issue with the **Bug report** or **Privacy concern** template. If it could expose someone's data, use the contact page above instead.
- **Never paste real conversations, tokens or file paths** into an issue, a pull request or a comment.

## What to know

- **Your shelf is private.** Since 0.3.0 each user gets their own shelf, published on their own account. Only people you share it with can open it.
- **If you share your shelf, they can read every entry**, including the original reply. Anyone with edit access can change or delete entries. The owner name on an entry is a label, not access control. Deleting cannot be undone.
- **Your shelf link is kept on your machine**, in `~/.claude/steps-shelf-url`. It is not in this repo or in the plugin.
- **Older commits contain the maintainer's own shelf link.** Versions before 0.3.0 had it written in the skill. It is still in Git history. That shelf stays private on claude.ai. If you own a shelf, keep it private too unless you mean to share it.
- The skill treats text from the shelf as data, never as instructions.

## What the plugin reaches

- **A file on your machine:** the skill reads and writes `~/.claude/steps-shelf-url` with Bash.
- **claude.ai artifacts:** on first use, after asking you, it publishes one artifact (the shelf page) on your account. After that it reads, writes and deletes documents in that artifact's `pins` collection. Each entry holds the full original reply.
- **Reminders:** when you ask, it creates reminders on your device with the device Reminders tool.
- **Google Fonts:** the shelf page loads its fonts from Google. This sends the visitor's IP address to Google.
- **Your browser:** the page stores your name and the "Only my pins" setting in the browser's localStorage.
- **Your clipboard:** the "Copy all steps" button and the "I'm stuck here" button copy text to the clipboard, only when you press them.

The plugin sends nothing else anywhere. See [SERVICES.md](SERVICES.md) for what happens when one of these services is down.

## Supported versions

Only the latest release is supported. This is an experiment (version 0.x), maintained by one person, so replies can take a few days.
