---
name: fast-commands
description: MA3 Vibe Fast Commands, which run a prompt that is exactly one grandMA3 command right away, without Codex. Use when the operator asks what they are, whether they are on, or to turn them on or off.
---

Only the operator switches Fast Commands. The plugin's hook does it before the prompt reaches you, so do not write the setting yourself or run anything for it.

- **Asked to turn them on or off:** the hook did not take the wording as the switch, or it did not run. Tell the operator to type `$ma3-vibe:fast-commands on` or `$ma3-vibe:fast-commands off`. On its own, `$ma3-vibe:fast-commands` says which it is.
- **They typed exactly that and you are reading this:** the hook did not run and nothing was switched. Say so, and what to do: open `/hooks` in the CLI, or Settings → Hooks in the desktop app, and trust "MA3 Vibe: Fast Commands" (needed again after each plugin update), then send it again.
- **Asked what they are:** with them on, an exact command such as `Go+ Sequence 1` or `clearall` runs on the station right away. Everything else goes to you, risky lines and a `Store` without a mode included.
