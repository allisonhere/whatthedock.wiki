# Install WhatTheDock

## Install

Install the latest release:

```bash
curl -fsSL https://raw.githubusercontent.com/allisonhere/whatthedock/main/scripts/install.sh | sh
```

The installer downloads the latest release binary, checks that it runs, and
puts it in `/usr/local/bin`. If that is not writable, it uses `~/.local/bin`.
Set `INSTALL_DIR` if you want another location.

Build from source:

```bash
go install github.com/allisonhere/whatthedock/cmd/whatthedock@latest
```

Run it:

```bash
whatthedock
```

Run the demo if you do not have Docker handy:

```bash
whatthedock --demo
```

---

[Documentation source at `39e749b`](https://github.com/allisonhere/whatthedock/blob/39e749bd532ac847bec527c2fc7e04cd6bc84252/README.md)
