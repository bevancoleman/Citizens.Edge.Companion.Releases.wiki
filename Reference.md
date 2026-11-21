# Reference

## Commands

Run `ce-companion help` for the full text, or `help <command>` in the terminal view. Read-only commands (`status`, `captures`, `logs`, `ocr-report`, `models`, `contacts aliases`, `truth stats|queue|history`) also work with no Companion running; the rest need one.

| Group | Commands |
|---|---|
| Run | `start` (also plain `ce-companion`), `daemon [--supervise]`, `client` (alias `tui`), `update [--check\|--download\|--apply]` |
| Captures | `capture`, `capture import <file>`, `captures [--status s] [--tag t] [--limit n]`, `captures --id <id>`, `annotations export` |
| Contacts | `contacts [text] [--tag t] [--exact] [--limit n] [--hidden]`, `contacts correct\|link\|unlink\|aliases\|tidy\|separate\|unmerge`, `tag <handle> <stance\|clear> [--note] [--org-tag [--org ORG]]`, `category <handle> <category\|clear>`, `lookup <handle>`, `now [--here\|--shared\|--all]`, `suggestions …` |
| Orgs | `orgs`, `orgs lookups on\|off`, `orgs refresh [--force]`, `orgs lookup <handle>`, `orgs trust <SID> <trust> [--stance s]` |
| Sync | `sync setup --url U --key K`, `sync status`, `sync now`, `sync share [--sightings off\|confirmed\|auto] [--stock on\|off] [--presence on\|off]` |
| Alerts | `notify`, `notify test [--kind hostile\|kos\|wary]`, `notify set <setting> <value>`, `voice`, `voice install` |
| Combat | `combat`, `combat auto-capture [off\|crime-stat\|leave-armistice-with-target]` |
| Commodity truth | `truth queue\|confirm\|unconfirm\|report\|reports\|resolve\|stats\|export\|import\|check\|history\|corpus` |
| Storage and upkeep | `storage [configure\|cleanup\|protect\|register]`, `maintenance [log\|run]`, `backfill`, `reevaluate` |
| Diagnostics | `status [--json]`, `logs [--errors\|--since 1h\|--crashes]`, `models`, `ocr-report`, `report` |

### Options

| Option | Meaning |
|---|---|
| `--sc-dir <dir>` | Star Citizen `LIVE` folder (alias `--log`; also `CE_SC_DIR`) |
| `--channel <c>` | `LIVE` (default), `PTU`, `EPTU`, `HOTFIX`, `TECH-PREVIEW` (or `CE_SC_CHANNEL`) |
| `--data-dir <dir>` | Data folder |
| `--port <n>` | WebSocket port (default 47823) |
| `--allow-origin <url>` | Extra allowed browser origin (repeatable) |
| `--no-capture` | `start` without screen capture and OCR |
| `--no-hotkey` | `start` without the global capture key |
| `--no-ui`, `--no-alt-screen` | Plain log output; or the live view on the normal screen so scrollback works |
| `--ocr-threads <n>` | OCR threads (default 2 while the game has focus, 4 otherwise) |
| `--json` | Machine-readable output on many commands |

### Stances, trust and categories

- **Stances:** `kos`, `hostile`, `wary`, `neutral`, `friendly`, `ally`, `unknown`.
- **Org trust:** `high`, `medium-high`, `medium`, `neutral`, `unknown`, `low`; `clear` returns to the default for that relationship.
- **Categories:** `my-org`, `org-affiliate`, `alliance`, `friend`, `frequent-party`, `mission-partner`, `encountered`, `stranger`.

### Notification settings (`notify set`)

| Setting | Values |
|---|---|
| `audio`, `mute`, `voice` | `on`/`off` (voice: the overlay says alerts aloud) |
| `volume` | 0-100 |
| `cooldown` | minutes |
| `desktop`, `desktop-hostile`, `desktop-kos`, `desktop-wary` | `on`/`off` (pop-ups; off by default) |
| `quiet`, `quiet-start`, `quiet-end` | `on`/`off`, `HH:MM` |
| `hostile`, `kos`, `wary`, `party`, `org-online` | `on`/`off`: which alerts are sent |

## Overlay settings

The overlay reads `<dataDir>/overlay.toml`. A missing file means the defaults. A file that does not parse also means the defaults, and the overlay's status strip shows the reason. Any key you leave out keeps its default.

| Key | Default | Meaning |
|---|---|---|
| `local_label` | `"LOC"` | Label of the local clock |
| `[[clocks]]` `label`, `zone` | none | Pinned clocks (IANA zone, e.g. `America/New_York`); party time zones fill the rest, about four clocks in all |
| `[window]` `width` | 320 | Panel width |
| `[window]` `calm_alpha` | 64 | Opacity (0-255) when calm |
| `[window]` `alert_alpha` | 235 | Opacity during an alert |
| `[window]` `calm_text_alpha` | 170 | Strength of text and icons when calm (255 = always full) |
| `[window]` `x`, `y` | unset | Start position, where the platform allows it (not Wayland) |
| `alert_hold_secs` | 20 | How long a wary alert stays on screen |
| `alert_solid_secs` | 20 | How long a hostile alert keeps the panel solid before easing back |
| `hover_solid_secs` | 5 | How long the panel stays solid after the mouse was last over it (0 = off) |
| `alert_hostile_hold_secs` | 300 | Maximum time a hostile or KOS alert stays unless dismissed |
| `alert_wakes` | true | A new alert shows a hidden overlay |
| `global_hotkeys` | true | Register global shortcuts with the desktop (false leaves every key alone) |
| `[hotkeys]` | none | Replace a default key: `toggle = "CTRL+SHIFT+ALT+F1"`; an empty string turns it off. `show`, `hide`, `scan`, `quit`, `move` have no default key |
| `hints` | `"always"` | When key hints show: `always`, `auto` (when the overlay appears), `off` |
| `hint_secs` | 10 | How long the hint legend stays up |
| `control_port` | 47824 | Port for `ce-overlay toggle` and friends |
| `[link]` `host`, `port`, `token_file` | `127.0.0.1`, 47823, `<dataDir>/token` | How the overlay finds the Companion |
| `[duration_secs]` | placeholders | Seconds per CZ timer kind, by name (e.g. `blue_printer = 300`); the panel says when it is using placeholders |
| `timer_ready_window_secs` | 600 | How long a finished timer shows "ready" before "expired" |
| `timer_warn_secs` | 10 | Pulse the panel this many seconds before ready (0 = off) |
| `timer_wakes` | true | A timer about to be ready shows a hidden overlay |
| `timer_sound` | true | Soft bell at 5 minutes, 1 minute, 30 seconds and each of the last 5 seconds |
| `[[location]]` `name`, `icon`, `timers`, `kind`, `places` | built-in CZ, Ruin, Security post, Exec hangars | The CZ sub-panels. `places` are words the overlay matches against your current location to suggest that sub-panel (it only suggests) |
| `[exec_hangar]` `epoch`, `phases` | placeholder | The exec hangar cycle: a start moment (RFC 3339) and the phases `{ name, secs }` in order |
| `[speech]` `enabled` | true | Spoken alerts (needs the voice pack) |
| `[speech]` `volume` | 0.8 | 0 to 1 |
| `[speech]` `voice` | `"af_heart"` | `af_heart`, `am_michael`, `bf_emma`, `bm_fable`, `am_fenrir`, `af_bella`, `af_alloy`, `am_adam`, `ff_siwis` |
| `[speech]` `accent` | `"auto"` | `auto` (follows the system locale), `uk`, `us`. Changes how words are said, not the voice |
| `[speech]` `style` | `"natural"` | `natural` or `ship-ai` (robotised with a short echo) |

## Environment variables

| Variable | Effect |
|---|---|
| `CE_SC_DIR`, `CE_SC_CHANNEL` | Where the game is, and which channel |
| `CE_UPDATE_URL` | Alternative update feed |
| `CE_AUTO_UPDATE=off` | No automatic updates |
| `CE_CREDENTIAL_STORE=file` | Keep the org sync key in a file instead of the OS keyring |
| `CE_NOTIFY=off` | No sound and no pop-ups |
| `CE_OCR_NICE=<0-19>\|off` | Priority of the reading thread (Linux, default 10) |
| `CE_NO_ALT_SCREEN=1` | Terminal view on the normal screen |
| `CE_FILE_LOG=off`, `CE_LOG_MAX_MB`, `CE_LOG_FILES` | Log file behaviour |

## Files in the data folder

| File | What |
|---|---|
| `companion.db` | Everything: events, contacts, captures, truth |
| `token` | Pairing token for /live and the overlay (keep private) |
| `captures/` | Screenshots and what was read from each |
| `overlay.toml` | Overlay settings |
| `ocr-settings.json`, `capture-privacy.json`, `capture-size.json` | Reading and capture settings |
| `voice/` | The voice pack, once installed |
| `logs/` | Log file and crash records |

## Ports

`47823` is the Companion's WebSocket and /live feed. `47824` is the overlay's own command socket. Both listen on `127.0.0.1` only.
