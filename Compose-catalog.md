# Compose catalog and curators

## Compose Catalog

The Compose catalog is a library of Compose files.

Use it when you want to keep a Compose file around, edit it safely, add notes,
or later make it live on a local or remote Docker host.

Open it from the command palette:

```text
Ctrl+K -> Curate Compose files
```

Catalog keys:

| Key | What it does |
|---|---|
| `Tab` | Switch between Library, Live, and Unused views |
| `j` / `k` | Move selection |
| `f` | Filter entries |
| `A` | Add a draft from a URL or path |
| `B` | Browse for a Compose file and add it as a draft |
| `N` | Start a blank draft |
| `Enter` / `l` | Preview an entry |
| `e` | Edit an entry |
| `c` | Create a runnable draft from a live stack |
| `S` | Save a live stack as a draft |
| `M` / `p` | Make the selected entry live |
| `s` | Change status: draft, live, or archived |
| `m` | Toggle missing/unused review |
| `n` / `t` | Edit note or tags |
| `a` | Archive or unarchive |
| `D` | Delete the catalog entry |

Notes are saved in catalog metadata and mirrored into a WhatTheDock comment
block at the top of the Compose file. That way the note travels with the YAML
instead of only living in the app.

Make Live asks for a destination path, shows conflicts, writes the Compose file
to the active local or SSH system, then runs `docker compose up -d`.

## Other Curators

Open these from `Ctrl+K`:

- `Curate Docker images`
- `Curate Docker networks`
- `Curate Docker volumes`

The keys are the same in each one:

| Key | What it does |
|---|---|
| `j` / `k` | Move through the list |
| `Space` | Select a removable item |
| `r` | Reload |
| `d` | Delete selected items |
| `y` / `Enter` | Confirm deletion |
| `n` / `Esc` | Cancel |

In-use items are shown, but they cannot be selected for removal.

---

[Documentation source at `39e749b`](https://github.com/allisonhere/whatthedock/blob/39e749bd532ac847bec527c2fc7e04cd6bc84252/README.md)
