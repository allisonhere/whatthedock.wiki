# Container clipboard

## Container Clipboard

Yank a container's configuration on one Docker host, switch hosts, paste it
on another — the vim-flavored `y` / `P` workflow:

```text
select container
y
switch host
P
review conflicts
deploy
```

`y` captures a container's full configuration (image, command, entrypoint,
env, ports, mounts, networks, restart policy, healthcheck, resource limits,
and more) into an in-session clipboard — shown as `[YANK: name]` in the
status bar. It persists while you switch between systems, and keeps a
short history of your last few yanks.

`P` checks the yanked container against whatever host you're currently on
— name/port collisions, whether the image needs pulling, whether a network
needs creating, bind-mount paths that don't exist there, secret-like env
vars — and shows a review screen before anything happens:

| Key | What it does |
|---|---|
| `Enter` | Open the paste for editing (name, ports, mounts, env, networks) before deploying |
| `d` | Deploy as-is (refused if there's a blocking conflict, e.g. a name collision) |
| `t` | Redirect any missing bind-mount source(s) to a placeholder directory, so a deploy isn't blocked on them |
| `Esc` | Cancel — the clipboard item is kept, so you can try again |

This is a **configuration clone, not a data migration**: named volumes are
created if needed, but volume and bind-mount *contents* are never copied
between hosts, and the source container is never touched. Env vars that
look like secrets (passwords, tokens, keys, ...) are flagged and their
values are never shown in the review screen.

A bind mount whose source directory doesn't exist on the destination is a
blocking conflict by default — Docker refuses to create a container with a
missing bind source. Press `t` to redirect it instead: WhatTheDock creates
an empty placeholder directory under
`~/.local/share/whatthedock/paste-placeholders/<container>/<mount>` on the
destination, points the mount at it so the deploy can proceed, and records
the *original* path as a label on the created container
(`com.whatthedock.paste.original-bind-source:<path-in-container>`) — visible
later via `docker inspect` or the Inspector, not just a one-time message.
The placeholder is empty: no data is migrated into it, and the confirm
screen says so again right before you deploy.

---

[Documentation source at `39e749b`](https://github.com/allisonhere/whatthedock/blob/39e749bd532ac847bec527c2fc7e04cd6bc84252/README.md)
