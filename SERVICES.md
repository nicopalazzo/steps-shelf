# Outside services

The plugin depends on these services. Here is what each one does and what happens when it is missing or down.

| Service | What it is used for | If it is down or missing |
|---|---|---|
| claude.ai artifacts (Anthropic) | Hosts the shelf page and its database, where every step is stored. | No shelf. You cannot open, tick or read your steps until it is back. Claude keeps new steps in the reply instead. Use **Copy all steps** regularly so you have your own copy. |
| Google Fonts | Fonts for the shelf page. | The page falls back to your system fonts. Everything still works. |
| GitHub | Hosts the code. You install and update the plugin from it. Runs the `check` workflow on each change. | You cannot install or update the plugin. An installed plugin and your shelf keep working. |
| Device Reminders tool (in the Claude app) | Creates reminders when you ask for one. | No reminders. Steps, ticks and the shelf still work. |
