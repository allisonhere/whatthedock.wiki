# Updates and diagnostics

## Updates

WhatTheDock can check GitHub releases for updates.

When an update is available, it asks before installing. If you say yes, it
downloads the matching release asset, verifies its signature, replaces the
running binary, and restarts.

The release signing key is baked into the app. Unsigned or invalid updates are
rejected.

Because the verifying key lives in the binary you are already running,
rotating the release signing key needs one manual reinstall (for example with
the install command above). An old binary cannot verify a release signed with
the new key, so it refuses the very update that would move you onto it; after
that one-time reinstall, self-updates resume. The release tool checks that the
configured signing key matches the baked verifier before it will run.

## Diagnostics

```bash
whatthedock doctor
```

`doctor` prints a read-only health report: app environment and config, Docker
connectivity for the active system, config/log file permissions, remote system
config and tunnel sockets, and every Compose file WhatTheDock has backed up
(flagging one that has lost keys its last backup still had). It never changes
anything — no tunnels started, no files written, no credentials read beyond a
yes/no "is one stored" check.

Add `--json` for machine-readable output. Exit codes are `0` (clean), `1`
(warnings), and `2` (failures).

---

[Documentation source at `39e749b`](https://github.com/allisonhere/whatthedock/blob/39e749bd532ac847bec527c2fc7e04cd6bc84252/README.md)
