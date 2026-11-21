# Using the Companion with your org

Your org can run its own small sync server. Members connect their Companion to it to share **friend-or-foe tags**, optionally **sightings**, **stock prices** and **presence**. Each org runs its own copy on its own Cloudflare account, so the data never sits on anyone else's server. Everything in [the solo guide](Using-the-Companion-on-your-own) still applies; this adds the org layer.

Sharing is **opt-in and off by default**. You choose what leaves your PC.

## Join your org's server

Your org officer gives you two things: the server **URL** and a **sync key**.

```
ce-companion sync setup --url https://<your org's server> --key <key>
# or read the key from stdin so it does not land in your shell history:
echo "<key>" | ce-companion sync setup --url https://<your org's server> --key -
```

The key is stored in your operating system's keyring (a 0600 file if there is none) and is never printed or logged. Setup checks the key works.

Then:

```
ce-companion sync status    # connection and what was last sent
ce-companion sync now       # push and pull right now (it also runs every minute)
```

## Choose what to share

```
ce-companion sync share --sightings confirmed --stock off --presence off     # the defaults
ce-companion sync share --sightings auto --stock on --presence on
```

| Setting | Values | What it shares |
|---|---|---|
| `--sightings` | `off`, `confirmed`, `auto` | Where you saw a contact. `confirmed` only sends the ones you confirmed; `auto` sends all. |
| `--stock` | `on`, `off` | Commodity prices you read. |
| `--presence` | `on`, `off` | Your shard and ship, so org mates can see who is online where. |

Your own personal tags and notes are **not** shared. Only org tags and the data above are.

## Org tags and personal tags

- A **personal tag** (`tag <handle> hostile`) is yours alone.
- An **org tag** is a rating the whole org sees. Officers post them: `ce-companion tag <handle> hostile --org-tag` (add `--org <ORG>` if you are in more than one). Everyone's Companion shows the org tag on that contact.
- Your personal tag **beats** the org tag for you. Other members' tags never overrule yours.

## Orgs on the Org tab

The **Org** tab lists your orgs first, then every org the Companion has seen. For each you see the member counts (people we know about out of the total RSI reports), how many were active in the last day, when one was last seen, and which shards.

![The Org tab: my orgs first, then known orgs, with stance, trust, members, activity and shards](images/03-org-list.png)

- Expand an org to set its **trust** and **stance**. Members inherit these live, so setting an org to hostile makes its members hostile unless you tagged them yourself.
- **Refresh from RSI** re-reads your orgs and their member lists (needs RSI lookups on).
- Click the members count to see the known members in Contacts.
- The member count is a **lower bound**: you only know the members the Companion has seen and looked up.

## Org alerts

`ce-companion notify set org-online on|off` switches the alert for org mates coming online. It depends on what your mates share, so presence sharing has to be on for them.

## For officers

Deploy the server from the `Citizens.Edge.Org` repository (about 15 minutes, free Cloudflare plan). It documents lockdown, voiding bad data and rotating the sync key. Treat the key like a password: anyone with it can read and write your org's shared data. Whoever controls the Cloudflare account controls the data, so turn on two-factor authentication and add a second owner.
