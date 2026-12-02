> **Modifications by Transformaiton.com (2026).** This file was rewritten as a customer guide. The software is still Caveman, Copyright 2026 Julius Brussee, used under the [Apache-2.0](./LICENSE) license. Transformaiton.com is not affiliated with or endorsed by Julius Brussee or the original Caveman authors. Original copyright and third-party notices stay in [NOTICE](./NOTICE).

# Caveman by Transformaiton.com

Caveman shortens what an AI coding agent says, and it can shrink logs, tables, and other tool output before the model reads them. Code, commands, file paths, and error text stay character for character.

That matters on a token bill. Providers charge for text the model reads and text it writes. Less of both can mean a lower invoice when the plan bills by usage. A flat monthly seat does not get cheaper only because the answers are shorter. The software itself is free. You keep paying the AI account you already use.

This repository is Transformaiton.com's public copy for small-business customers. Install commands below download the published Caveman 5.1.0 release, which this copy tracks.

- [What it does](#what-it-does)
- [What this looks like](#what-this-looks-like)
- [Small-business use cases](#small-business-use-cases)
- [Requirements](#requirements)
- [Install](#install)
- [Quick start](#quick-start)
- [Commands](#commands)
- [Published measurements](#published-measurements)
- [Troubleshooting](#troubleshooting)
- [Built and supported by Transformaiton.com](#built-and-supported-by-transformaitoncom)
- [Credits](#credits)
- [License](#license)

Full steps: [docs/INSTALL.md](docs/INSTALL.md) and [docs/USAGE.md](docs/USAGE.md). The per-agent command table stays in [INSTALL.md](INSTALL.md).

## What it does

Two separate savings, and you can use either one.

**Shorter answers.** After install, the agent drops greetings, recap, and filler. The first sentence is the answer. Negatives (`not`, `never`, `no`, `only`), numbers, and units stay. Your own prompt is not rewritten. Three levels ship:

| Command | What you get |
|---|---|
| `/caveman` | Short sentences. The default voice. |
| `/ultracave` | Tighter fragments. Each fact once. |
| `/megacave` | An optional Classical Chinese reply. English meaning is in [Day-to-day use](docs/USAGE.md#shorter-answers). Leave this off if you want English. |

On Codex the same commands start with `$` instead of `/` (`$caveman`).

**Less text read.** The local runtime compresses tool output on your machine before it is sent to the model. Repeated log lines fold. A table keeps the unusual rows and records what was folded. The original bytes are stored on disk first, and the agent can ask for them back. If a transform cannot be parsed, is not smaller, or cannot store the original, the input passes through unchanged.

A third, optional piece picks a model and an effort level per question (`caveman login`). That one talks to the original Caveman service. Leave it off if every request should go only to the provider you already pay. Details are in [SECURITY.md](SECURITY.md).

## What this looks like

Same fix, fewer words. This pair is the original project's illustration of one React answer. They counted it as 63 tokens and 20 tokens with tiktoken `o200k`. It is one example, not an invoice.

| Ordinary answer | Caveman answer |
|---|---|
| The reason your React component is re-rendering is likely because you're creating a new object reference on each render cycle. When you pass an inline object as a prop, React's shallow comparison sees it as a different object every time, which triggers a re-render. I'd recommend using useMemo to memoize the object. | New object ref each render, so React re-renders. Wrap the prop in `useMemo`. |

The picture below is the original project's recording of that shorter-answer mode (`docs/assets/caveman-demo.gif`). This environment has no model login, so Transformaiton.com did not re-record it.

![Original project recording: a terminal switches among ordinary, caveman, ultracave, and megacave answers to the same React re-render question](docs/assets/caveman-demo.gif)

The next two pictures are a real local run on this checkout, with no API key. The command was `caveman-engine compress`, built here with `CGO_ENABLED=0 go build -o caveman-engine ./engine/cmd/caveman-engine` (version string `dev`). Log and CSV compression do not use the tree-sitter code parser, so this build is enough for these two samples. Code files need the release build. Input files are the repository samples [engine/evals/fixtures/build.log](engine/evals/fixtures/build.log) and [engine/evals/fixtures/customer_revenue.csv](engine/evals/fixtures/customer_revenue.csv). The JSON is the engine's stderr, pretty-printed with `python3 -m json.tool`. After a normal install, `caveman tools compress` calls this same engine.

The build log is 1,536 estimated tokens before and 132 after (`o200k_base`, basis `inferred`). The repeated "compiling module" lines fold. The link error and the fatal line stay. `caveman-engine retrieve` with the printed handle returned the original file byte for byte.

![Terminal: caveman-engine compress on the sample build log, with the error kept and the token report showing 1536 to 132 inferred tokens](docs/assets/sample-log-compress.png)

The customer table is 527 estimated tokens before and 180 after (same counter, `inferred`). Ordinary `ok` rows fold into a summary. The `review` row and the `FAILED chargeback review` row stay. Retrieve returned the original CSV byte for byte. `lossless_to_model: false` means the model sees the folded form. The full file remains on disk.

![Terminal: caveman-engine compress on the sample customer revenue CSV, unusual rows kept, token report 527 to 180 inferred tokens](docs/assets/sample-csv-compress.png)

`inferred` means a local estimate. It is not a line on a provider bill. Providers count differently, and cached tokens are cheaper than new ones on some plans.

## Small-business use cases

- **The website or the internal tool.** A coding agent reads test logs, diffs, and long files on every turn. Folding repeated lines cuts the text you pay to send, and the error that matters stays in the prompt.
- **The customer export.** A bookkeeper or office manager asks an assistant to look through a CSV. The sample run above keeps the chargeback and the review row, and stores the full sheet locally.
- **The afternoon of pasting.** Support notes, build output, and spreadsheet rows get pasted into an assistant several times a day. Shorter answers and smaller inputs lower a usage invoice. They do not change the price of a flat seat.
- **More than one agent.** Claude Code, Cursor, Codex, Gemini CLI, GitHub Copilot, and the other agents in the [install table](INSTALL.md) can share one install. The installer skips anything you do not have.

## Requirements

| Need | Detail |
|---|---|
| Computer | A normal Mac, Windows PC, or Linux machine. No GPU. |
| Node.js | **22.13 or newer** for the local runtime (compression, stats, setup). **18 or newer** is enough for the shorter-answer skill alone. Check with `node --version`. Install from [nodejs.org](https://nodejs.org). |
| Disk | Room for the install and a local recovery database, normally under `~/.caveman/` (or `CAVEMAN_HOME`). The line-selection model inside the runtime is about 3.6 MB and runs on the CPU. See [trim-2](docs/technical/trim-2.md). |
| API key | Use the login or API key your agent already has (Claude, ChatGPT or Codex, Gemini, or another agent in the install table). Caveman does not replace that account. |
| Optional account | `caveman login` turns on automatic model choice. It is a free account on the original Caveman service, and it sends part of the conversation there. Skip it if you do not want that. |
| Money | The tool is free under Apache-2.0. Transformaiton.com does not charge for this copy. You still pay your AI provider. There is no separate Caveman fee for the local skill or the local compressor. A plan that charges per request or per credit, such as GitHub Copilot premium requests, bills the same for a short answer and a long one. See [Honest numbers](docs/HONEST-NUMBERS.md). |

CLI usage statistics are on by default: commands run, token counts, a random install id, the operating system, and IP address. They do not include prompts, code, file paths, or scripts. Turn them off with `caveman telemetry off` or by setting `DO_NOT_TRACK=1`. The full list is in [SECURITY.md](SECURITY.md).

## Install

Do this once per computer.

1. Install [Node.js](https://nodejs.org) 22.13 or newer if `node --version` is older. Use 18 or newer only if you want the shorter-answer skill and not the local compressor.
2. macOS, Linux, WSL, or Git Bash. This downloads the published 5.1.0 installer from the original project:

```bash
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.sh | bash
```

3. Windows, PowerShell 5.1 or newer:

```powershell
irm https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.ps1 | iex
```

4. When a terminal is attached, the installer then starts setup: `caveman setup` if that command is already this release or newer, otherwise `npx -y @caveman-ai/cli@5.1.0 setup`. With no terminal, it prints that command as `Next:`. Run the printed command.
5. Open the agent you already use. If the short voice is not already on, type `/caveman` (or `$caveman` in Codex).

Preview without writing anything:

```bash
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.sh | bash -s -- --dry-run
```

Prefer to read the script before it runs:

```bash
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.sh -o install.sh
bash install.sh
```

From a clone of this repository, `bash install.sh` (or `pwsh install.ps1` on Windows) runs the installer in the checkout, then the published CLI at 5.1.0.

Shorter answers only, no local compressor, Node.js 18 or newer:

```bash
npx skills add JuliusBrussee/caveman -g
```

One agent, or the full list of 30-plus agents, flags, and uninstall: [docs/INSTALL.md](docs/INSTALL.md) and [INSTALL.md](INSTALL.md).

## Quick start

```bash
caveman status
caveman doctor
```

`caveman status` shows what is on. `caveman doctor` prints one problem per line and a fix.

In the agent:

| You type | What happens |
|---|---|
| `/caveman` | Short English answers. Codex: `$caveman`. |
| `/ultracave` | Shorter fragments. |
| `/caveman off` or `stop caveman` | Ordinary answers again. |
| `/caveman-help` | The modes and commands on one screen. |
| `/caveman-stats` | Token usage for this Claude Code session. |

Compress a file locally, then restore it:

```bash
caveman tools compress < notes.txt
caveman tools retrieve ccr_0123456789abcdef0123456789abcdef
```

The handle in the second command is the one the first command prints. The example handle above is the shape from the manual, not a live id.

Day-to-day tasks, the skills that install with Caveman, and privacy switches: [docs/USAGE.md](docs/USAGE.md).

## Commands

In the terminal:

```bash
caveman claude          # or codex, gemini, opencode, and the other supported agents
caveman status
caveman doctor
caveman setup
caveman stats
caveman learn
caveman tools compress
caveman telemetry off
caveman on browse
caveman off browse
```

`caveman login` is the optional original-project account for automatic model choice. Skip it for a local-only setup.

In the agent, these skills install with Caveman. Names in code are the names the installer writes:

`caveman`, `ultracave`, `megacave`, `caveman-commit`, `caveman-review`, `caveman-help`, `caveman-stats`, `caveman-compress`, `cavecrew`, `caveman-setup`, `caveman-discover`, `caveman-learn`, `caveman-manage`, `caveman-optimize`, `caveman-explore`, `caveman-evidence-review`, `investigate-first`, `lean-build`, `surgical-patch`, `safe-refactor`, `migration`, `verify-and-stop`.

| Command | What it does |
|---|---|
| `/caveman-commit` | A one-line conventional commit message. |
| `/caveman-review` | One finding per line. |
| `/caveman-compress` | Shrinks a memory file such as `CLAUDE.md` and keeps a backup. This command sends that file to your configured model. |
| `cavecrew` | Helper agents that find, edit, and review code. |

<!-- BENCHMARK-TABLE-START -->
<!-- BENCHMARK-TABLE-END -->

The markers above are the slot the repository benchmark harness fills. They are empty until that harness runs.

## Published measurements

These numbers are the original project's, from files in this repository. They are not a promise about your invoice, and Transformaiton.com did not re-run them.

**Shorter answers.** On the 3.1.0 skill text, ten prompts, one run, output length only, tiktoken `o200k`, model `claude-opus-5-5`: median output was 3% lower for `/caveman`, 35% lower for `/ultracave`, and 9% lower for `/megacave` than a plain "Answer concisely." instruction. The rules have changed since that measurement. No quality-equivalence claim is published. Source: [docs/HONEST-NUMBERS.md](docs/HONEST-NUMBERS.md) and [evals/snapshots/results.json](evals/snapshots/results.json).

**Less text read.** A 32-task Claude Code comparison, one trial each, model `claude-sonnet-5-5`, committed in [benchmarks/trim2-bench/results/claude-REPORT.md](benchmarks/trim2-bench/results/claude-REPORT.md):

| | Direct | Caveman |
|---|---:|---:|
| Tasks passed | 32/32 | 32/32 |
| Input tokens, including cache and recovery | 2,447,108 | 2,047,020 (16.3% lower; 95% bootstrap interval 5.1% to 26.6%) |
| Session cost at list prices in that run | $1.6615 | $0.9482 (42.9% lower) |
| Cache-write tokens | 497,432 | 212,966 (57.2% lower) |

The full-file review control cost more on the Caveman side ($0.0205 to $0.0210, reported as −2.5%). The legal task and the finance task used more input tokens because folded text was retrieved, and still cost less in that run. Three recovery calls were counted, all outside the coding tasks. Zero cache busts. The report calls this a controlled benchmark, not a production bill.

## Troubleshooting

| What you see | What to do |
|---|---|
| `node` is missing, or the version is below 22.13 and you want compression | Install Node.js 22.13 or newer from [nodejs.org](https://nodejs.org), then run the installer again. |
| `npm error code EALLOWGIT` | The 5.1.0 installer adds the npm 12 git flag itself. If you are typing `npx` by hand, use `npx --allow-git=root -y github:JuliusBrussee/caveman#v5.1.0`. |
| "no agents detected" | Install the coding agent first, then run the installer again. `bash install.sh --list` from a clone prints every supported agent. |
| Answers are ordinary length | Type `/caveman`. On Codex type `$caveman`. |
| Answers are in Classical Chinese | That is `/megacave`. Type `/caveman` for short English, or `stop caveman` for ordinary English. |
| `caveman: command not found` | Run the "Next:" command the installer printed. |
| You want usage statistics off | `caveman telemetry off` or set `DO_NOT_TRACK=1`. |
| You want it removed | `npx -y github:JuliusBrussee/caveman -- --uninstall`. On npm 12 add `--allow-git=root` before `-y`. Skill only: `npx skills remove JuliusBrussee/caveman -g`. |

More cases: [docs/INSTALL.md](docs/INSTALL.md#troubleshooting) and [docs/USAGE.md](docs/USAGE.md#troubleshooting).

## Built and supported by Transformaiton.com

Transformaiton.com is an AI consultancy for small businesses. We share Caveman with our customers and help them install it, read what it changes, and turn pieces off.

- Website: [https://transformaiton.com/](https://transformaiton.com/)
- Email: [info@transformaiton.com](mailto:info@transformaiton.com)
- GitHub: [https://github.com/Transformaiton](https://github.com/Transformaiton)

Write to us if you are a customer and you want help deciding whether to install, whether a number on a screen is a bill, or how to turn a feature off. Product defects in Caveman itself are tracked by the original project: [github.com/juliusbrussee/caveman/issues](https://github.com/juliusbrussee/caveman/issues).

## Credits

Caveman was created by Julius Brussee and the contributors to the original project: [https://github.com/juliusbrussee/caveman](https://github.com/juliusbrussee/caveman).

Copyright 2026 Julius Brussee. Third-party work is listed in [NOTICE](NOTICE) and [LICENSING.md](LICENSING.md).

Transformaiton.com is not affiliated with or endorsed by Julius Brussee or the original Caveman authors.

### Acknowledgments

Caveman builds on other open-source work. Full texts are in [NOTICE](NOTICE):

- [pxpipe](https://github.com/teamchong/pxpipe) (`claude-image-proxy` contributors, MIT), the image pipeline ported in `engine/pixel/`.
- [Qwen Code](https://github.com/QwenLM/qwen-code) (Google LLC and Qwen, Apache-2.0), for MCP permission matchers adapted in `@caveman-ai/cli`.
- [chromedp](https://github.com/chromedp/chromedp) (Kenneth Shaw, MIT), used by `browse/`.
- [Spleen](https://github.com/fcambus/spleen) (Frederic Cambus, BSD-2-Clause), [GNU Unifont](https://unifoundry.com/unifont/) (OFL-1.1 / GPLv2 with the font-embedding exception), [Geist](https://vercel.com/font) (Vercel and basement.studio, OFL-1.1), `@clack/prompts`, and [ASD-STE100](https://www.asd-ste100.org/).

## Modifications by Transformaiton.com

Transformaiton.com changed the customer documentation in this copy: this README, [docs/INSTALL.md](docs/INSTALL.md), [docs/USAGE.md](docs/USAGE.md), a pointer in [docs/README.md](docs/README.md), English meanings under the Classical Chinese examples in `skills/caveman/README.md` and `skills/megacave/README.md`, the matching `dist/caveman.skill` package, two screenshots under `docs/assets/`, and the modifications note in [NOTICE](NOTICE). The program behavior was not changed. Those documentation changes are Copyright 2026 Transformaiton.com and are released under the Apache License, Version 2.0.

## License

[Apache-2.0](./LICENSE), the whole repository. Older releases and third-party notices: [LICENSING.md](LICENSING.md) and [NOTICE](NOTICE). "Caveman" and the rock logo are trademarks of Julius Brussee.

```bibtex
@software{brussee2026caveman,
  author = {Brussee, Julius},
  title  = {Caveman: why many token when few do trick},
  year   = {2026},
  url    = {https://github.com/juliusbrussee/caveman}
}
```
