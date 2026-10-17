# Develop WhatTheDock

Run the normal checks:

```bash
make check
```

That runs:

- `gofmt -l .`
- `go test ./...`
- `go test -race ./...`
- `go vet ./...`
- `go build -buildvcs=false ./...`

Run locally from source:

```bash
go run -buildvcs=false ./cmd/whatthedock
```

Run the demo from source:

```bash
go run -buildvcs=false ./cmd/whatthedock --demo
```

Build a binary:

```bash
go build -buildvcs=false -o whatthedock ./cmd/whatthedock
./whatthedock
```

Print the version:

```bash
whatthedock --version
```

More detail:

- [Container and Compose creation workflow](https://github.com/allisonhere/whatthedock/wiki/Creation-details)

## What it uses TideUI for

WhatTheDock uses [TideUI](https://github.com/allisonhere/tideui) for the shared
terminal UI pieces: panes, borders, rows, overlays, themes, and status bars.

Docker behavior, Compose behavior, settings, actions, and app state live here in
WhatTheDock.

![TIDE logo](https://raw.githubusercontent.com/allisonhere/whatthedock/main/images/TIDE-small.png)

---

[Documentation source at `39e749b`](https://github.com/allisonhere/whatthedock/blob/39e749bd532ac847bec527c2fc7e04cd6bc84252/README.md)
