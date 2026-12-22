
## What was installed on the filesystem

**1. Phpactor 0.18.1 (MIT) — via Composer, ~47 MB**
- `~/.config/composer/vendor/` — the phpactor package tree and its dependencies
- `~/.config/composer/composer.json` + `composer.lock` — Composer's global manifest, now requiring `phpactor/phpactor ^0.18.1` (this file was created/updated by the install)
- `~/.local/bin/phpactor` — a symlink to `~/.config/composer/vendor/bin/phpactor`; `~/.local/bin` is on your PATH via `.bashrc`/`.profile`, which is how Mayoi finds it
- A sha256-verified phar (2026.11.22.0) was briefly placed at `~/.local/bin/phpactor` but couldn't run without iconv; it was **replaced** by the symlink above — the phar is gone

**2. Mayoi PHP plugin — one 571-byte file**
- `~/.mayoi/plugins/php/plugin.json` — registers language server `php.server` for languages `php` and `phtml`, launching `phpactor --no-interaction language-server` over stdio. User plugins are enabled by default, so no settings change was needed. No entry script or other files required.

**3. Runtime state (created on first run — already present)**
- `~/.cache/phpactor/` — `index/` (per-project symbol index) and `worse-reflection/`
- `~/.config/composer/vendor/phpactor/phpactor/extensions/` — phpactor's extension-manager state

**Nothing else.** Your Mayoi repo is untouched (`git status` clean), no system files were changed, and no sudo was used — the iconv config change was yours.

## How it starts
- **Automatic** — Mayoi starts phpactor when the first PHP or PHTML document opens in a folder. Nothing to launch by hand.
- The first time per project, phpactor indexes it (a few seconds; cached afterwards in `~/.cache/phpactor`).
- A running Mayoi picks up plugin-folder changes live — no restart needed for plugin edits.

## How it stops
- **Automatic** — quitting Mayoi stops every language server and waits for the processes to exit. Closing a folder retires its servers too.
- Closing a PHP *tab* does **not** stop it — the server stays up (index stays warm) until Mayoi quits.
- **Manual** — **Plugins → Show Language Servers** → choose `php.server` → **Restart** (stops the old process, starts a fresh one). If phpactor crashes, Mayoi says why and offers Restart.
- **Force** — `pkill -f phpactor`. Mayoi notices the process ended and starts it again the next time a PHP document opens (it retries a few times).

## To uninstall, if you ever want to
```bash
rm ~/.local/bin/phpactor                          # the symlink
composer global remove phpactor/phpactor          # the 47 MB tree
rm -rf ~/.mayoi/plugins/php                       # the Mayoi plugin
rm -rf ~/.cache/phpactor                          # optional: index cache
```

Since the cache already exists, you've likely tested it — if not: open `action/Ai.php` in your `php-desktop-comfy` project and try F12, hover, or `Ctrl+Space`.
