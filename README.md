# Control room

For many agents at once: a line of numbers below, a board at the side. A dark theme for the [Weavr](https://weavr.dev) app.

- Quiet greens and greys for the whole window, always dark. The sixteen colours of the terminals stay those of Weavr.
- Little room between the panes, and square corners.
- Places for two mods: [Status line](https://github.com/weavr-dev/mod-status-line) at the bottom and [Agent board](https://github.com/weavr-dev/mod-agent-board) on the right.

**The two mods do not come with it.** Install them as well, `weavr-dev/mod-status-line` and `weavr-dev/mod-agent-board`, and turn them on. Without them you get the colours alone.

A theme is a file with colours and sizes. It has no script and asks for no permission.

## Install

In the Weavr app, open the page for mods and themes (up to version 1.0.7: **Settings → Mods and designs**). Find **Control room** in the list, or enter its address:

```text
weavr-dev/theme-control-room
```

It is copied to your computer. If it is not used at once, press **Use**. To go back, choose another one on the same page.

## Change it

Everything is in [`design.json`](design.json). Fork this repository, change a colour and enter the address of your fork in the app. The fields are described in the [guide for authors](https://github.com/weavr-dev/weavr-app/blob/main/docs/mods.md#designs).

## Licence

[Apache-2.0](LICENSE). Copyright 2026 The Weavr authors.
