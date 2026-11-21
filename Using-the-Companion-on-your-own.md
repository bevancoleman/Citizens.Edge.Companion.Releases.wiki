# Using the Companion on your own

Everything here works without an org and without sharing anything. It all stays on your PC.

## Contacts: who you have met

Every player handle the Companion reads (from the HUD, chat, a target panel, the party list or the game log) becomes a **contact**. Open the **Contacts** tab on /live, or run `ce-companion contacts`.

- **Overview first, detail on demand:** each row shows a stance badge, the handle, the player's current org, when you last saw them, the shard, and where and in what ship you last saw them. Click a row to expand it; click the handle for the full contact page.
- **RSI lookups:** the Companion looks up each handle's public RSI profile (main org, affiliations, and whether the player hides any orgs). It is polite about it: one request at a time, rate-limited and cached. Turn it off with `ce-companion orgs lookups off`.
- **Misread names:** screenshot text is sometimes read wrongly (`PCP30` for `PCP3O`). The Companion merges obvious misreads into the real handle automatically (`contacts tidy`). To fix one by hand: `contacts correct <misread> <correct>`.
- **Alts and renames:** `contacts link <handle> <other>` says two handles are the same person. Only **warnings** carry across a link, so a wrong link can make someone look more dangerous but never safer.

![The Now list: a hostile, two wary contacts and the friends nearby, each with stance, org badge and trust](images/02-contacts-now.png)

*Contacts, Now tab: who is around you, hostiles and wary contacts first.*

### Navigating between people and orgs

On the /live page the icons tell you what a link does:

| Icon | Opens |
|---|---|
| Person | That contact's page |
| Building | That org's page, expanded and highlighted |
| People | The contacts list filtered to that org's known members |

From a contact, click the org (building) to see the org; from an org row, click its member count (people) to see its members.

![The Contacts list filtered to one org, with the building icon opening the org and the people icon filtering to its members](images/05-contacts-filtered-by-org.png)

*The list after choosing "members of NMBS". The chip at the top removes the filter.*

![The Org tab with one org opened and highlighted, showing its settings and a View members link](images/04-org-opened-from-contact.png)

*An org opened from a contact: highlighted, expanded, with its trust and stance settings.*

## Friend or foe

Give a contact a **tag** to say where they stand: `kos`, `hostile`, `wary`, `neutral`, `friendly`, `ally`, or `clear` to remove it. Set it on the contact's page, or with `ce-companion tag <handle> hostile --note "ganked me at Lorville"`. A personal tag is yours alone.

- **KOS** and **hostile** are threats. **Wary** is a lesser heads-up: someone to keep an eye on, not necessarily a threat.
- You can also say **how you know someone** (`category <handle> friend`, `frequent-party`, `mission-partner`, `encountered`, `stranger`, and so on).

### Stances you did not set

If you have not tagged someone, their stance can be inherited:

1. A **personal tag** always wins.
2. A **warning on a linked handle** (an alt) applies.
3. Otherwise the stance of their **org**. You rate orgs yourself on the Org tab or with `orgs trust <SID> high|medium-high|medium|neutral|unknown|low --stance hostile`. The most hostile of someone's current orgs wins, so a friendly org never hides a hostile one.
4. **Hidden orgs:** if someone's RSI profile hides their **main org**, or hides **two or more** orgs, they are treated as at least **wary**, unless one of their orgs already gives a warning. One hidden affiliation on its own does not count. Having no orgs at all does not either.

![A contact page for someone who hides their main org: stance Wary, with the RSI profile and the reason](images/06-contact-detail-wary.png)

*A contact the Companion marks wary because their main org is redacted.*

Trust follows the same order, and a warning always caps trust at low. The full table is in CONTACT-RATING.md.

## Alerts

When a **KOS**, **hostile** or **wary** contact shows up, the Companion alerts you once per level per session: sound by default, plus a spoken line if you installed the voice pack, plus a pop-up if you turn desktop notifications on.

```
ce-companion notify                       # show the settings
ce-companion notify test --kind hostile   # hear it
ce-companion notify set volume 60
ce-companion notify set quiet on          # with quiet-start / quiet-end HH:MM
ce-companion notify set wary off          # stop wary alerts
ce-companion notify set desktop on        # pop-ups (off by default)
```

**Spoken alerts** need the voice pack (about 126 MB), downloaded only when you run `ce-companion voice install`. Nothing is fetched otherwise. Choose the voice and style in `overlay.toml` (see the [reference](Reference#overlay-settings)).

## The overlay

`ce-overlay` is a small panel over the game. It fades to nearly transparent when calm and comes up solid for an alert, a timer, or when you hover the title strip. Most of it is **click-through**, so it does not block the game; only the title strip, buttons and alert rows take the mouse.

- **Show, hide and control it** with `ce-overlay toggle`, `show`, `hide`, `move`, `nudge left|right|up|down`, `quit`, or by keyboard. The key legend on the panel shows the keys; the first key to press is the hint key.
- **Global shortcuts** go through the desktop's shortcut portal (KDE Plasma 6, GNOME 48), so they also appear in your desktop's shortcut settings, where you can rebind them. The Linux defaults use the Windows/Meta key and the numeric keypad: `Meta+Num0` shows the key hints, `Meta+Num1`..`9` act on what the panel shows, `Meta+Shift+Num8/2/4/6` move it with no mouse.
- **Alerts** wake a hidden overlay. A wary alert stays 20 seconds; a hostile or KOS alert stays until dismissed or 5 minutes.
- **CZ timers and clocks** show countdowns for the Contested Zone loop and the exec hangar cycle, plus local and party time zones. The timer durations ship as **placeholders** until you measure them in game and enter them in `overlay.toml`; the panel says when it is using placeholders.

![The overlay during a KOS and a wary alert: banners, the contacts nearby, recent activity and the event log](images/overlay-alert.png)

*An alert. The panel comes up solid and lists who triggered it and why. Names here are made up.*

![The same overlay when calm: fainter, with the contacts and activity still listed](images/overlay-calm.png)

*Calm. The panel fades back so it does not cover the game.*

The tabs at the bottom of the panel are the context modes: **General** (events and scans), **Trade** (`$`), **Mining** and **CZ**. The mode key moves to the next one; the panel key moves between the sub-panels of a mode.

![The CZ mode with a timer running on the Checkmate sub-panel](images/overlay-cz-timer.png)

*CZ mode: a timer started with the number keys. Times marked "unconfirmed" are placeholders.*

To see what it looks like without the game or a Companion, run `ce-overlay --demo`: it shows sample contacts and alerts and never connects to anything.

There is no settings screen. Everything is set in `<dataDir>/overlay.toml`; see the [reference](Reference#overlay-settings).

## Commodity prices and the Truth tab

Take a screenshot of a commodity terminal and the Companion reads the prices. The **Truth** tab lists rows it is least sure about, with a crop of the original. Confirm or correct them; confirmed rows make the reader better and are never overwritten. This is optional.

## Storage and cleanup

Screenshots take space. The default budget is 10 GB. Captures stay as full PNGs for 30 days, then shrink to a small preview, and are removed after 180 days, sooner if the budget is nearly full. **Favourites, evidence, and anything you confirmed or annotated are never removed.** Automatic cleanup is off until you run `ce-companion storage configure --enable`, and it only runs while the game is closed. `ce-companion storage cleanup` shows what it would do without doing it.

## Privacy checklist

- Nothing is shared unless you set up org sync (see [the org guide](Using-the-Companion-with-your-org)).
- Only the game window is captured, and never when something covers it.
- Contact details beyond a handle are kept out of the Companion's logs.
