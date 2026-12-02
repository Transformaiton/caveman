> **Modifications by Transformaiton.com (2026).** This install guide was added for Transformaiton.com customers. Installer URLs still point at the published Caveman 5.1.0 release, which the software depends on. Transformaiton.com is not affiliated with or endorsed by Julius Brussee or the original Caveman authors. Copyright and third-party notices: [NOTICE](../NOTICE). License: [Apache-2.0](../LICENSE).

# Install Caveman

Caveman by Transformaiton.com. One install covers the coding agents already on the computer. This page is the customer procedure. The full per-agent table, flags, and update command stay in the repository root [INSTALL.md](../INSTALL.md), which the installer tests read.

Day-to-day use is in [USAGE.md](USAGE.md). The product page is the [README](../README.md).

## Before you start

1. Check Node.js.

```bash
node --version
```

2. Use the row that matches the version you have.

| `node --version` | What you can install |
|---|---|
| 22.13 or newer | The shorter-answer skill and the local runtime (compression, stats, setup). This is the install to use. |
| 18, 19, 20, 21, or 22.0 through 22.12 | The shorter-answer skill. The runtime waits until Node.js is 22.13 or newer. |
| Older than 18, or `node` is not found | Install Node.js from [nodejs.org](https://nodejs.org), then come back. |

3. Hardware. A normal Mac, Windows PC, or Linux machine. No GPU. Leave a little disk space for the program and for a recovery database, normally `~/.caveman/` (or a folder you set as `CAVEMAN_HOME`). The line-selection model inside the runtime is about 3.6 MB.

4. Account. Keep the login or API key your agent already uses. The local skill and the local compressor do not need a second key. `caveman login` is optional and talks to the original Caveman service. Skip it for a local-only setup. Cost notes are on the [README](../README.md#requirements).

## Step by step

### macOS, Linux, WSL, or Git Bash

The command downloads the published installer for Caveman 5.1.0 from the original project. This copy tracks that version.

```bash
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.sh | bash
```

Read the script first if you want to see it before it runs:

```bash
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.sh -o install.sh
bash install.sh
```

Preview, and write nothing:

```bash
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.sh | bash -s -- --dry-run
```

### Windows

PowerShell 5.1 or newer:

```powershell
irm https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.ps1 | iex
```

### What the installer does

- Looks for supported agents on the machine (Claude Code, Cursor, Codex, Gemini CLI, and the others in the [root table](../INSTALL.md)).
- Uses each agent's own install path.
- Skips agents you do not have. Running it again is safe.
- When a terminal is attached, starts setup: `caveman setup` if that command is already this release or newer, otherwise `npx -y @caveman-ai/cli@5.1.0 setup`. With no terminal, prints that command as `Next:`. Run the printed command.

### From a clone of this repository

```bash
bash install.sh
```

Windows, from the clone:

```powershell
pwsh install.ps1
```

That runs `installer/install.js` from the checkout, then the published `@caveman-ai/cli` at 5.1.0. Flags such as `--dry-run`, `--only`, and `--list` work the same way:

```bash
bash install.sh --list
bash install.sh --dry-run
```

### Shorter answers only

Node.js 18 or newer. This does not install the local compressor.

```bash
npx skills add JuliusBrussee/caveman -g
```

Then type `/caveman` in the agent (`$caveman` in Codex). `stop caveman` returns to ordinary answers.

## One agent

Most people can stop after the one-liner. Use a single-agent command when you want to name the target. On npm 12 or newer, a hand-typed `npx -y github:...` command needs `--allow-git=root` in front of `-y`. The 5.1.0 `install.sh` and `install.ps1` add that flag themselves.

| Agent | Command |
|---|---|
| Claude Code | `claude plugin marketplace add JuliusBrussee/caveman && claude plugin install caveman@caveman` |
| Cursor | `npx -y github:JuliusBrussee/caveman -- --only cursor` |
| Codex CLI | `npx -y github:JuliusBrussee/caveman -- --only codex` |
| Gemini CLI | `gemini extensions install https://github.com/JuliusBrussee/caveman` |
| GitHub Copilot | `npx -y github:JuliusBrussee/caveman -- --only copilot --with-init` |
| Windsurf | `npx skills add JuliusBrussee/caveman -a windsurf -g` |

Inside an existing Claude Code session, the same plugin install is:

```text
/plugin marketplace add JuliusBrussee/caveman
/plugin install caveman@caveman
```

Every other agent, the update command, and the meaning of each flag are in [INSTALL.md](../INSTALL.md) at the repository root. Update the Claude Code plugin with the qualified name:

```bash
claude plugin update caveman@caveman
```

## Check the install

```bash
caveman status
caveman doctor
```

`caveman status` lists what is on. `caveman doctor` prints one problem per line and a fix. Open the agent and type `/caveman` if answers are still ordinary length.

## Uninstall

```bash
npx -y github:JuliusBrussee/caveman -- --uninstall
```

npm 12 or newer:

```bash
npx --allow-git=root -y github:JuliusBrussee/caveman -- --uninstall
```

If you installed only the skill:

```bash
npx skills remove JuliusBrussee/caveman -g
```

## Troubleshooting

| What you see | What to do |
|---|---|
| `caveman: Node.js (≥18) or Bun required` | Install Node.js from [nodejs.org](https://nodejs.org). The runtime needs 22.13 or newer. |
| `Node N too old. Need Node ≥18.` | Upgrade Node.js, then run the installer again. |
| Skills installed, and a note that the runtime needs Node 22.13 | The short voice is in. Upgrade Node.js, then run `npx -y @caveman-ai/cli@5.1.0 setup`. |
| `npm error code EALLOWGIT` | Use the 5.1.0 one-liner above, or add `--allow-git=root` to a hand-typed `npx github:` command. |
| "no agents detected" | Install the coding agent, then run the installer again. `bash install.sh --list` from a clone prints the supported ids. Force one with `--only <id>` from that list. |
| `caveman: command not found` | Run the `Next:` command the installer printed. |
| Claude plugin update says the plugin was not found | Use `claude plugin update caveman@caveman`. The short name `caveman` does not resolve. |
| You want to see changes before they happen | Add `--dry-run`, as in the preview command above. |
| Bun, and no Node.js | The installer can place skills. Compression and setup still need Node.js 22.13 or newer. |

Security reports for the original project go through its [private advisory page](https://github.com/JuliusBrussee/caveman/security/advisories/new), not a public issue. Customer questions about this copy: [info@transformaiton.com](mailto:info@transformaiton.com).
