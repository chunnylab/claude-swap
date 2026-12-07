# claude-swap

Switch [Claude Code](https://claude.com/claude-code)'s `~/.claude/settings.json` between named profiles with one command, moving between your native Claude subscription and an alternate provider (such as Z.AI / GLM) right away.

```console
$ claude-swap
Select a profile  (Up/Down or j/k, Enter to switch, q to cancel)
  > claude  (active)
    zai

$ claude-swap zai
✓ switched to zai  -> /home/you/.claude/settings.json
```

Each profile is a complete `settings.json` stored in `~/.claude/profiles/<name>.json`. Switching copies the chosen profile over `~/.claude/settings.json` after backing up the previous one. Works on Linux, macOS, and Windows.

---

## Why

Claude Code reads provider, model, and env config from `settings.json`. Pointing it at another backend (a proxy like Z.AI, a company gateway, or a different model default) normally means editing that file by hand and remembering to put the original back. `claude-swap` turns that into `claude-swap zai` and `claude-swap claude`.

Before installing a profile, it validates the JSON (using `python3` or `jq` on Linux/macOS when available; see [Requirements](#requirements)) and replaces `settings.json` atomically, so a broken profile never corrupts your live config. Each switch backs up the previous `settings.json` to `~/.claude/profiles/.backups/` (keeping the last 10).

If you hand-edit `settings.json` after switching, `claude-swap status` warns about the drift, and `claude-swap save <name>` writes those changes back to the profile. Real profiles with API tokens live under `~/.claude/` and never enter this repo; only sanitized `*.json.example` templates are committed.

## Install

### Linux / macOS

```bash
git clone https://github.com/chunnytechmate/claude-swap.git
cd claude-swap
./install.sh
```

Or one-liner:

```bash
curl -fsSL https://raw.githubusercontent.com/chunnytechmate/claude-swap/main/install.sh | bash
```

The interactive installer copies `claude-swap` to `~/.local/bin` (adding it to your PATH if needed), imports your current `settings.json` as the `claude` profile, and prompts for your Z.AI API key with a masked confirmation. On `y`, it saves the `zai` profile while inheriting your `permissions` block (so `bypassPermissions` applies in Z.AI mode too) and prints the exact file path so you can edit it later.

```console
Enter your Z.AI API key (from https://z.ai, leave blank to skip): ******
Save key abcd12...wxyz to the Z.AI profile? [y/N] y

✓ Z.AI profile saved successfully.
  File: /home/you/.claude/profiles/zai.json
  To edit later: claude-swap edit zai  (or open the file above)
```

For non-interactive installs, pass the key up front: `ZAI_API_KEY=... ./install.sh`.

### Windows (PowerShell)

```powershell
git clone https://github.com/chunnytechmate/claude-swap.git
cd claude-swap
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

Or one-liner:

```powershell
irm https://raw.githubusercontent.com/chunnytechmate/claude-swap/main/install.ps1 | iex
```

This installs to `%LOCALAPPDATA%\claude-swap\bin`, adds it to your user PATH, and creates a `claude-swap.cmd` shim so `claude-swap` works in any new terminal.

## Requirements

- Linux / macOS: `bash`. JSON validation uses `python3` or `jq` if installed; if neither is present, switches remain atomic without pre-checking JSON syntax. `claude-swap update` needs `curl` or `wget`.
- Windows: PowerShell 5.1 or newer (built into Windows 10 and 11).

## Using it

The installer sets up both profiles. Run `claude-swap` with no arguments to open an interactive picker: move with Up/Down (or `j`/`k`), press Enter to switch, or `q` to cancel.

```text
Select a profile  (Up/Down or j/k, Enter to switch, q to cancel)
  > claude  (active)
    zai
```

The picker redraws using ANSI/VT escape sequences, supported natively by Windows Terminal, VS Code, ConPTY, and standard Linux/macOS terminals. You can also pass the profile name directly:

```bash
claude-swap zai       # use Z.AI / GLM
claude-swap claude    # back to native Claude
```

If you skipped the key during install or want to edit the profile later:

```bash
claude-swap edit zai  # opens the profile in $EDITOR
```

To rotate a key from the terminal, `changekey` prompts with hidden input and masked confirmation, replaces only the token, and re-applies immediately if that profile is active:

```bash
claude-swap changekey        # change the zai key (default profile)
claude-swap changekey zai    # explicit
```

Profiles live at `~/.claude/profiles/zai.json` (Linux/macOS) or `%USERPROFILE%\.claude\profiles\zai.json` (Windows).

> After switching, restart Claude Code (or reload the IDE window) so the new `env` and model settings take effect.

## Updating

Update the script in place from GitHub on Linux, macOS, or Windows:

```bash
claude-swap update
```

This pulls the latest script from `main` and replaces only the `claude-swap` executable; your profiles and API keys stay untouched. If you are already on the latest version, it reports that and exits without changes.

To pull from a fork or another branch, set `CLAUDE_SWAP_REPO_RAW` (see [Security](#security) for the checks that still apply).

## Commands

| Command | What it does |
| :--- | :--- |
| `claude-swap` | Interactive arrow-key picker (falls back to `status` when piped) |
| `claude-swap <name>` | Switch to `<name>` (e.g. `zai`, `claude`) |
| `claude-swap list` | List profiles (`*` = active) |
| `claude-swap status` | Show active profile and check for drift |
| `claude-swap which` | Print active profile name only (scriptable) |
| `claude-swap save <name>` | Save current `settings.json` into a profile |
| `claude-swap edit <name>` | Open a profile in `$EDITOR` |
| `claude-swap changekey [name]` | Replace the API key in a profile (default `zai`) |
| `claude-swap update` | Update claude-swap from GitHub |
| `claude-swap help` | Print usage |

## Shortcuts

Optional shell aliases for even shorter commands:

```bash
# ~/.bashrc / ~/.zshrc
alias cz='claude-swap zai'
alias cc='claude-swap claude'   # note: shadows the `cc` C compiler on some systems
alias cs='claude-swap status'
```

PowerShell (`$PROFILE`):

```powershell
function cz { claude-swap zai }
function cc { claude-swap claude }
function cs { claude-swap status }
```

## How it stores things

```
~/.claude/
├── settings.json                 # the live config Claude Code reads
└── profiles/
    ├── claude.json               # your profiles (complete settings.json each)
    ├── zai.json                  # gitignored (contains your API token)
    ├── .active                   # name of the current profile
    └── .backups/                 # timestamped copies of previous settings.json
```

## Security

`claude-swap` has no package dependencies: it is a single bash script for Linux/macOS and a single PowerShell script for Windows, with no npm or pip packages. Optional `python3` or `jq` only add stricter JSON validation (see [Requirements](#requirements)).

API tokens stay local in `~/.claude/profiles/*.json` with mode `600` (directory `700`). The repo contains only sanitized `*.json.example` templates and gitignores real profiles. The installer reads your key without echoing it and never passes it through process arguments where other local processes could inspect it.

`claude-swap update` fetches over HTTPS only with TLS >= 1.2 (including redirects) and verifies the download before replacing anything: shebang/marker check, minimum size check, version marker, and a full syntax parse (`bash -n` or PowerShell `Parser`). The file is staged next to the target and renamed atomically, so a failed update never breaks the installed command and never touches your profiles. Setting `CLAUDE_SWAP_REPO_RAW` allows pointing `update` at a fork or branch; non-HTTPS URLs are refused unless that override is explicitly set, in which case a warning is printed.

Profile names are restricted to `[A-Za-z0-9][A-Za-z0-9._-]{0,63}`, blocking path traversal such as `../../evil`. Every switch validates JSON, writes the backup of `settings.json` with mode `600`, and installs the new file atomically. A corrupt profile aborts without touching the live config.

Found a vulnerability? Open a GitHub issue, or contact the author privately for sensitive reports.

## Notes

Profiles are whole files. If your `claude` profile has a `permissions` block and your `zai` profile does not, switching to `zai` drops those permissions. Keep any settings you want in both modes in both profiles, or add them once and re-`save`.

### Environment variables

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `CLAUDE_SWAP_HOME` | `~/.claude` | Config root it manages (`settings.json` + `profiles/`) |
| `CLAUDE_SWAP_BIN` | `~/.local/bin` (Linux/macOS) | Install location for the `claude-swap` command |
| `CLAUDE_SWAP_REPO_RAW` | `.../claude-swap/main` | Source URL for `update` and the installers |

## Uninstall

Remove the command, profiles, and backups:

```bash
# Linux / macOS
rm -f ~/.local/bin/claude-swap
rm -rf ~/.claude/profiles ~/.claude/.settings.*   # also removes your saved keys
# (and remove the aliases from ~/.bashrc / ~/.zshrc if you added them)
```

```powershell
# Windows
Remove-Item "$env:LOCALAPPDATA\claude-swap" -Recurse -Force
Remove-Item "$env:USERPROFILE\.claude\profiles" -Recurse -Force
```

The live `~/.claude/settings.json` (or `%USERPROFILE%\.claude\settings.json`) is left in place so Claude Code continues working with whichever profile is active.

Current version: 1.5.2.

## License

MIT. See [LICENSE](LICENSE).
