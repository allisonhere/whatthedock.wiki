# Release WhatTheDock

## Release

The release helper is a small TUI:

```bash
go run ./cmd/release
```

It shows the branch, latest tag, commit log, and diff since the last tag. It can
build, sign, tag, push the tag, and create the GitHub release.

Use a dry run first:

```bash
go run ./cmd/release -dry-run
```

Release binaries are signed with an ed25519 signature. Generate the signing key
once with:

```bash
go run ./cmd/release -genkey
```

Keep the private key in `WHATTHEDOCK_SIGNING_KEY`, or save it to the
gitignored `.whatthedock-signing-key` so you don't have to export it each time
(the environment variable wins if both are set). Do not commit it.

The release tool refuses to run when the configured key doesn't match the
public key baked into `internal/update/verify.go`, since a release signed that
way would be rejected by every installed app. Update the two together when
rotating.

---

[Documentation source at `39e749b`](https://github.com/allisonhere/whatthedock/blob/39e749bd532ac847bec527c2fc7e04cd6bc84252/README.md)
