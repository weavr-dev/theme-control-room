# Control room

Almost black with green, for many agents at once: with a place for a line of numbers and a board. A dark theme for the [Weavr](https://weavr.dev) app.

![The Weavr window in almost black with green: two terminals, the agent board on the right and the status line along the bottom](pictures/overview.png)

The pictures show a made-up shop. “Demo Agent” stands for the coding agent you use.

## What you get

Every part of the window has a colour of this theme: the list of terminals, the tabs, the terminals, menus, questions and buttons.

| Part | Colour |
| --- | --- |
| Terminals | `#0c0d0c` |
| List of terminals and panels | `#131513` |
| Cards, menus and questions | `#1c1f1c` |
| Text, and quieter text | `#e6ece4`, `#a6b2a4` |
| The mark of what is chosen, main buttons, and the sign for finished | `#a4dc6c` |

Between two panes there is a little room, and their corners are square.

The theme has places for two mods: [Status line](https://github.com/weavr-dev/mod-status-line) at the bottom and [Agent board](https://github.com/weavr-dev/mod-agent-board) on the right. **They do not come with it.** Without them you get the colours alone, and the terminals have the whole room:

![The same window without the two mods](pictures/without-mods.png)

![The command list is open over the terminals](pictures/menu.png)

These stay as they are in Weavr: the sixteen colours that programs in a terminal use, the signs for working and waiting, the font, and the width of the list.

## How to use it

1. Press **Use** beside **Control room** under **Settings → Mods and themes → Installed**.
2. The same page then says **Not here: status-line, agent-board**. Press **Look in the gallery**, install the two by `weavr-dev` and turn them on. They take their places by themselves.
3. To go back, press **Use** beside another theme or beside **Weavr**, the look everybody starts with.

Weavr stays dark after you went back. If you had it otherwise before, choose that again under **Settings → Look and language → Colours**.

Using a theme puts the panels of all mods back to the sides they have of their own, except these two.

## Settings

It has none. It has dark colours only: if you choose **Light** under **Settings → Look and language → Colours**, you see Weavr's own light colours with the room and the places of this theme.

## What it may do

Nothing. A theme is a file with colours and sizes. It has no script and asks for no permission.

## Install

1. In the Weavr app open **Settings → Mods and themes → Browse** and choose **Control room**.
2. Press **Install**. It is copied to your computer, and nothing changes yet.
3. Press **Use**.

Without the list it works too: enter `weavr-dev/theme-control-room` at the end of **Installed**.

To take it away, use another theme first. Then there is **Remove** beside this one under **Installed**.

## Change it

Everything is in [`design.json`](design.json). Fork this repository, change a colour and enter the address of your fork in the app. The fields are described in the [guide for authors](https://github.com/weavr-dev/weavr-app/blob/main/docs/mods.md#themes).

## Licence

[Apache-2.0](LICENSE). Copyright 2026 The Weavr authors.
