# Citizen's Edge Companion: user guide

The Companion runs on the PC you play Star Citizen on. It reads the game's log, takes a screenshot of the game window when you press a key, reads the screenshot, and builds a private picture of the people and places you meet. You see it in three places: the **overlay** (a small panel over the game), the **terminal view**, and the **/live page** in your browser.

Pick the guide that fits you:

| You are | Read |
|---|---|
| New to it, or playing alone or with friends | [Getting started](Getting-started), then [Using the Companion on your own](Using-the-Companion-on-your-own) |
| A member of an org that uses a shared org server | [Getting started](Getting-started), then [Using the Companion with your org](Using-the-Companion-with-your-org) |
| An org officer setting up the server | The deploy guide in the `Citizens.Edge.Org` repository, then [Using the Companion with your org](Using-the-Companion-with-your-org) |
| Looking up a command, setting or file | [Reference](Reference) |

## What it will and will not do

- It is **read-only towards the game**. It reads `Game.log` and captures the game window only. It never writes to the game folder and never touches the game's memory or input, so it does not interfere with Easy Anti-Cheat.
- It is **local by default**. The Companion listens on `127.0.0.1` only and the browser needs a pairing token. Nothing leaves your PC unless you turn sharing on.
- It captures **only the Star Citizen window**. There is no full-desktop fallback. See Capture privacy.
- The /live page, the overlay and the terminal view only talk to the Companion on your PC. They never contact RSI or other sites themselves. The Companion does the lookups and passes the results on.

## Platform status

Linux (KDE Plasma) is the tested platform. Windows is written but has not yet been run on a real machine; expect rough edges (see WINDOWS.md).
