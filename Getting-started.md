# Getting started

## Install

Download from the releases page for the Citizen's Edge Companion (the public `Citizens.Edge.Companion.Releases` repository).

- **Linux:** `CitizensEdgeCompanion-linux-x64.AppImage` (updates itself), or the `ce-companion-linux-x64.tar.gz` archive, which holds `ce-companion`, the `ce-overlay` panel and the OCR models.
- **Windows:** `CitizensEdgeCompanion-win-x64-Setup.exe`, or the portable zip. It is unsigned for now, so Windows SmartScreen will warn.

Uninstalling never deletes your data folder.

## First run

1. Start Star Citizen (or have it installed; the Companion can read old logs without the game running).
2. Run `ce-companion` in a terminal. It finds the game's `LIVE` folder in the usual places. If it cannot, tell it: `ce-companion --sc-dir "<path to StarCitizen/LIVE>"`. To watch another channel use `--channel PTU` (also `EPTU`, `HOTFIX`, `TECH-PREVIEW`).
3. On start-up it reads your existing logs (this can take a while the first time), then prints a **/live link**. Open it in your browser. The link carries the pairing token, so only you can use it.
4. The terminal now shows the live view. Type `help` for commands. Leaving the view stops the Companion; for an always-on background copy use `ce-companion daemon` instead, then `ce-companion client` to look in.

Your data lives in `~/.local/share/citizens-edge-companion/` (Windows: `%LOCALAPPDATA%\CitizensEdgeCompanion`): the database, screenshots, settings and logs.

![The /live Overview tab: location, contract, contact counts, last capture, ship and shard, then the event feed](images/01-overview.png)

*The Overview tab. Everything on these screenshots is made-up demo data.*

## Try it without the game

`ce-companion demo` runs the whole Companion on made-up players and orgs, so you can look around before you ever start Star Citizen. It uses a scratch folder (nothing of yours), its own port, and does no capture, no RSI lookups and makes no sounds. Press Ctrl-C (or type `quit`) to stop it; the next run starts fresh.

- Open the /live link it prints to see the same pages as in this guide.
- Run `ce-overlay --data-dir <the folder it prints>` to see the overlay on the same data. (`ce-overlay --demo` alone shows the overlay with sample data and no Companion.)
- To run commands against it from another terminal, use the line it prints (it sets `XDG_RUNTIME_DIR` so the commands find the demo and not a real Companion).

The demo cast: a friendly salvage partner, a hostile (tagged by you), a contact whose main org is hidden (so wary), a contact in a wary org, and a few others.

## Take a screenshot

Press the capture key (**Scroll Lock** by default; `--no-hotkey` turns it off and you can bind `ce-companion capture` in your desktop's shortcut settings instead). The Companion grabs the game window, reads it in the background and adds what it found: the contacts on screen, a commodity terminal's prices, a target panel, and so on.

Reading runs at low priority so the game keeps the CPU. While you are in the middle of a fight, background reads are held back; the live view says when that is happening.

It will refuse to capture if anything covers the game window, as a privacy measure.

## The three views

- **Terminal view:** status, a scrolling feed and a prompt for every command. Tab completes, Up and Down give history, PgUp and PgDn scroll.

![The terminal view: the Companion's status, what it knows now (player, ship, location, shard), the feed, and the result of the now command listing four contacts](images/terminal-now.png)

*The terminal view in demo mode, after typing `now`. The top panes are status; below is the feed and the prompt.*

![The orgs command listing five orgs with relationship, trust, stance and known members](images/terminal-orgs.png)

*`orgs` lists your orgs and the ones it has seen, with the trust and stance members inherit.*
- **/live page:** the same data in your browser, in five tabs: **Overview** (what is happening now), **Captures** (every screenshot and what was read from it), **Contacts**, **Org** and **Truth** (review and correct what was read from commodity terminals).
- **Overlay:** a small see-through panel on top of the game for alerts, timers and clocks. See [the overlay](Using-the-Companion-on-your-own#the-overlay).

## Updating

`ce-companion update --check` compares with the latest release. `--download` fetches it and `--apply` installs it and restarts (it refuses while a Companion is running). Installed copies check for you every 6 hours, but only while the game is closed. `CE_AUTO_UPDATE=off` stops that.

## If something goes wrong

- `ce-companion status` shows whether it is tailing the log, the capture queue and the lookup backlog.
- `ce-companion logs --errors` shows recent warnings and crashes.
- After a crash, `ce-companion report` offers to open a pre-filled GitHub issue. It sends nothing itself; you review the form and submit it.
