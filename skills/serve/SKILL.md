---
name: serve
description: Serve a directory of HTML over a lightweight local web server, for when a page needs a real origin (fetch of sibling files, ES modules, service workers) rather than file://. Detects an already-installed server, falls back across several, and gives OS-aware install guidance if none is present. Use when the user wants to preview, host, or serve an OKF bundle or any static site locally.
---

# serve — a directory of HTML, on a local origin

Most OKF pages open straight from disk (`file://`) — reach for this skill only
when a page needs an **origin**: `fetch()` of sibling files, ES module imports,
or service workers, all of which browsers block on `file://`.

A bundle is just a folder, so "serving" it is pointing any static file server at
that directory. Don't install anything until you've checked what's already
there.

## 1. Use what's already installed (in this order)

Try these in sequence and use the first that exists. Serve the current
directory; pick a port (8000 is conventional). Print the URL for the user.

| Tool | Command | Usually present on |
|------|---------|--------------------|
| **Python 3** | `python3 -m http.server 8000` | macOS, Linux (almost always) |
| **PHP** | `php -S localhost:8000` | macOS, many Linux |
| **Ruby** | `ruby -run -e httpd . -p 8000` | macOS (ships Ruby) |
| **Node** | `npx --yes serve -l 8000` *or* `npx --yes http-server -p 8000` | anywhere Node is installed |
| **Caddy** | `caddy file-server --listen :8000` | if installed (single binary) |
| **busybox** | `busybox httpd -f -p 8000` | minimal Linux |

Detect with `command -v python3 || command -v php || …` before running, so you
don't suggest a tool the user lacks.

## 2. If none is installed — OS-aware install guidance

Pick the instruction for the user's OS and prefer a tiny, single-purpose server.

- **macOS** — Python 3 usually ships with the Xcode Command Line Tools
  (`xcode-select --install`). Otherwise: `brew install caddy` (or
  `brew install miniserve` for a tiny Rust binary).
- **Linux** — install Python 3 from the distro
  (`apt install python3` / `dnf install python3` / `pacman -S python`), or a
  dedicated server: `apt install caddy` / `dnf install caddy` /
  `pacman -S caddy`. `miniserve` and `darkhttpd` are good lightweight
  alternatives.
- **Windows** — `winget install caddy`, `scoop install caddy`, or
  `choco install caddy`. If Node is present, `npx --yes serve` needs no install.

## Notes

- These are **static** servers — they only read files off disk; nothing is
  written or uploaded. Stop with Ctrl-C.
- Bind to `localhost` for a private preview; only bind to `0.0.0.0` if the user
  explicitly wants other devices on their network to reach it.
- For a one-off share rather than a live origin, remember a bundle also travels
  fine as a zip — no server required.
