# Find your way around

## Finding Things

There are two search helpers:

- Press `Ctrl+K` for the command palette. Type what you want, then press
  `Enter`.
- Press `?` for Help. Inside Help, press `/` and type a word like `catalog`,
  `logs`, `delete`, or `systems`.

That is usually faster than remembering every key.

## Main Keys

| Key | What it does |
|---|---|
| `j` / `k` or `Up` / `Down` | Move around |
| `Tab` / `Shift+Tab` | Move between panes |
| `Left` / `Right` | Move between panes |
| `Enter` | Open/select the focused item |
| `Space` | Expand/collapse a stack row; pause/resume logs in Logs |
| `/` | Filter containers and stacks; in Logs, filter log lines |
| `r` | Refresh Docker state |
| `s` | Start/stop the selected container |
| `Alt+r` | Restart the selected container |
| `n` | Create a container or Compose service |
| `m` | Edit the selected service; on a stack row, edit the whole stack |
| `C` | Clone the selected container/service |
| `y` | Yank the selected container's configuration (Container Clipboard) |
| `P` | Paste the yanked container onto the current host |
| `D` | Delete the selected container/service; on a stack row, delete the whole stack |
| `u` | Pull latest image and recreate in place |
| `e` | Open a shell in the selected running container |
| `c` | Copy selected details |
| `o` | Open a selected port, mount, or Compose path |
| `q` / `Ctrl+C` | Quit |

## Logs, Problems, And Stats

| Key | What it does |
|---|---|
| `l` | Show logs |
| `L` | Expand logs across most of the screen |
| `e` / `w` / `i` / `a` in Logs | Show errors, warnings, info, or all log lines |
| `f` / `End` in Logs | Jump to the end and follow live output |
| `Home` / `PgUp` / `PgDn` in Logs | Move through log history |
| `c` in Logs | Copy all currently visible (filtered) log lines to the clipboard |
| `Esc` in Logs | Clear the active log filter |
| `p` | Show problems |
| `a` in Problems | Ask the configured AI provider to analyze the selected problem |
| `g` | Show stats graphs |

AI analysis is opt-in. It only runs when you press `a` in Problems, and only
after you configure a provider in Settings.

## Dashboard

Press `d` for the Dashboard.

It shows a quick view of the host, running containers, CPU, memory, network
activity, and problems.

| Key | What it does |
|---|---|
| `j` / `k` | Move through rows |
| `Enter` | Open the highlighted container |
| `p` | Jump to Problems |
| `Esc` / `q` / `d` | Close Dashboard |

Mouse wheel and click work where the terminal supports them.

---

[Documentation source at `39e749b`](https://github.com/allisonhere/whatthedock/blob/39e749bd532ac847bec527c2fc7e04cd6bc84252/README.md)
