# Docker systems and host power

## Systems

Press `S` to manage Docker systems.

You can:

- switch between systems
- test a connection
- add a local or SSH system
- edit a system
- delete an inactive system

System keys:

| Key | What it does |
|---|---|
| `Enter` | Switch to the selected system |
| `t` | Test the selected system |
| `a` | Add a system |
| `e` | Edit a system |
| `d` | Delete an inactive system |
| `Ctrl+S` while editing | Save |
| `Esc` | Cancel/close |

Supported system types:

- `local`: Docker on this machine, using normal Docker defaults unless you set
  a host.
- `ssh`: a tunnel to a remote Docker socket.

SSH auth modes:

- `config/agent`: use your normal SSH config, keys, and agent.
- `keychain`: store the SSH password in the OS keychain, not in
  `settings.json`.
- `password prompt`: let `ssh` ask for the password each time.

To add one: install Docker on the remote host and confirm your user can reach
its socket there (`ssh user@host docker ps`), then give the system a name and
the SSH host (either `user@host` or a host alias from `~/.ssh/config`).
WhatTheDock opens a local unix socket and forwards the remote Docker socket
over SSH, so nothing Docker-related needs to listen on the network. Key-based
auth (or an agent) is the smoothest choice; if you use a password, the
`keychain` mode keeps it in the OS keychain rather than `settings.json`.

Settings live in your platform config directory. On Linux that is usually:

```text
~/.config/whatthedock/settings.json
```

## Shut Down / Reboot Host

Open from `Ctrl+K`:

- `Shut down host machine`
- `Reboot host machine`

Both gracefully stop every running container on the current host first,
then run the actual OS-level shutdown/reboot — locally or over SSH,
matching whatever system you're currently connected to. An itemized
confirm screen lists exactly which containers will be stopped before
anything happens.

Confirmation is deliberately not a single keypress. Because the same actions
are reachable from the command palette, the confirm screen requires you to
type the host's own name before the action is armed, so a mis-highlighted row
can't power off a machine by accident. `Esc` cancels.

The OS command runs non-interactively (`sudo -n ...`) so it never hangs
waiting for a password on a terminal that isn't there. If the host needs
one, WhatTheDock asks for it in-app — a masked prompt, never a terminal
handoff — and retries with it piped to `sudo -S`. Wrong password just
reopens the prompt; `Esc` always cancels. If you'd rather never be asked,
configure passwordless `sudo` for `shutdown` on the host once and this
never comes up again.

Not available in demo mode — there's no real host behind it.

---

[Documentation source at `39e749b`](https://github.com/allisonhere/whatthedock/blob/39e749bd532ac847bec527c2fc7e04cd6bc84252/README.md)
