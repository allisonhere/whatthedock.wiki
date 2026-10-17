# Create and edit containers

Press `n` to create something new. Press `m` to edit what is selected.

Useful keys in the create/edit form:

| Key | What it does |
|---|---|
| `[` / `]` | Switch between Compose and standalone modes; a multi-service Compose file is handled as a stack |
| `Up` / `Down` / `Tab` | Move between fields |
| `h` / `l` or `Left` / `Right` | Change choices or move the cursor in text fields |
| `Enter` | Move to the next field; on the Compose file field, browse |
| `Ctrl+O` | Browse for a Compose file |
| `Ctrl+Y` | Edit the Compose YAML directly |
| `Ctrl+P` | Open the small create/edit Compose catalog picker |
| `Ctrl+S` | Validate or save changes |
| `Ctrl+Enter` / `Alt+Enter` | Show the final confirmation |
| `Esc` / `q` | Cancel/close |

Compose support is practical, not magical:

- A single-service Compose file can be edited as a service.
- A multi-service Compose file is treated as a stack.
- Editing a stack row edits the whole Compose file.
- Editing one service in a stack asks whether you mean that service or the
  whole stack.
- Local and SSH systems both work for Compose reads, writes, and `docker compose`
  runs.

## Safe applies and recovery

Writing to a Compose file is treated as something you may want to undo:

- Before every apply, WhatTheDock snapshots the target file to a timestamped
  sibling (`compose.yaml.whatthedock-YYYYMMDD-HHMMSS.bak`) and keeps the newest
  ten.
- The confirmation screen shows a real diff of the file that will be written —
  the added and removed lines exactly as the merge will produce them — not just
  a generated preview.
- Only the fields you actually changed are merged in. Keys the form doesn't
  manage (`build`, `container_name`, `network_mode`, depends-on, comments, ...)
  are left untouched.
- `Restore last compose backup` (from `Ctrl+K`) puts the newest backup back,
  snapshotting the current file first so the restore is itself reversible. Run
  `u` (Replicate) afterwards to bring the running service up to match. Works on
  local and SSH systems.
- `whatthedock doctor` (see below) also flags any Compose file that is missing
  unmanaged keys its last backup still had.

For the full form and file browser workflow, see [Creation details](https://github.com/allisonhere/whatthedock/wiki/Creation-details).

---

[Documentation source at `39e749b`](https://github.com/allisonhere/whatthedock/blob/39e749bd532ac847bec527c2fc7e04cd6bc84252/README.md)
