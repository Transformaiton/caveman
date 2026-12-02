> **Modifications by Transformaiton.com (2026).** This usage guide was added for Transformaiton.com customers. Commands and package names are the ones the software actually runs. Transformaiton.com is not affiliated with or endorsed by Julius Brussee or the original Caveman authors. Copyright and third-party notices: [NOTICE](../NOTICE). License: [Apache-2.0](../LICENSE).

# Use Caveman

Caveman by Transformaiton.com. This page is what to do after [install](INSTALL.md). The product page, including a local compression run and the original project's published measurements, is the [README](../README.md).

You pay your AI provider for text the model reads and writes. Caveman is there to make both smaller when the plan bills that way. The tool is free. A flat monthly seat, and a plan that charges per request (GitHub Copilot premium requests are the case the original project documents), do not get a smaller bill only because an answer is shorter. See [Honest numbers](HONEST-NUMBERS.md).

## Shorter answers

In the agent:

| You type | Result |
|---|---|
| `/caveman` | Short sentences in English. The usual choice. Codex uses `$caveman`. |
| `/ultracave` | Shorter fragments. Each fact once. |
| `/megacave` | Classical Chinese. The reply is not English. The meaning of the project's sample line is: a new object reference is created on each render, so the component re-renders; wrap it in `useMemo` and that stops. Type `/caveman` when you want English. |
| `/caveman status` | Shows the mode. On a host with no mode hook, the reply includes `(not tracked by this host)`. |
| `/caveman off` | Ordinary answers. `stop caveman` does the same. |
| `/caveman-help` | Modes and commands on one screen. |

Code, shell commands, paths, and error text stay character for character. Your prompt is left as you typed it. Security warnings and irreversible steps stay in full sentences.

The original project measured output length once, on the 3.1.0 skill text, ten prompts, model `claude-opus-5-5`, tiktoken `o200k`: median output 3% lower for `/caveman`, 35% lower for `/ultracave`, and 9% lower for `/megacave` than typing "Answer concisely." The rules have changed since. No quality-equivalence claim is published. Source: [HONEST-NUMBERS.md](HONEST-NUMBERS.md).

A recording of the three voices, shipped with the original project, is [docs/assets/caveman-demo.gif](assets/caveman-demo.gif). Transformaiton.com did not re-record it. A full agent session needs a model login, which this documentation environment does not have.

## Less text for the model to read

The local runtime folds tool output on the computer before the provider sees it. The original is stored first. A result that is not smaller, or that cannot be stored, is sent unchanged.

The pictures on the [README](../README.md#what-this-looks-like) are a real run of `caveman-engine compress` from this checkout, with no API key, on two sample files that ship in the repository:

| Sample | What stayed | Estimated tokens (`o200k_base`, `inferred`) |
|---|---|---|
| [engine/evals/fixtures/build.log](../engine/evals/fixtures/build.log) | The link error and the fatal line. Repeated compile lines folded. | 1536 before, 132 after. Engine field `ratio` was 0.9140625. |
| [engine/evals/fixtures/customer_revenue.csv](../engine/evals/fixtures/customer_revenue.csv) | The `review` row and the `FAILED chargeback review` row. Ordinary `ok` rows folded into a summary. | 527 before, 180 after. Engine field `ratio` was 0.6584440227703985. |

`inferred` is the engine's own label. It is a local estimate, not a provider invoice. `lossless_to_model: false` means the model saw the folded form. `caveman-engine retrieve` with the printed handle returned each original file byte for byte.

After install, the customer commands are:

```bash
caveman tools compress < notes.txt
caveman tools retrieve ccr_0123456789abcdef0123456789abcdef
```

Replace the handle with the one `compress` printed. The handle in the example is the shape shown in the manual.

The original project's 32-task comparison (one trial each, `claude-sonnet-5-5`) is summarized on the [README](../README.md#published-measurements) and written up in [benchmarks/trim2-bench/results/claude-REPORT.md](../benchmarks/trim2-bench/results/claude-REPORT.md). Session cost in that run was $1.6615 to $0.9482. The full-file review control cost more. Treat it as their controlled run, not as your next invoice.

## A normal work day

```bash
caveman status
caveman doctor
caveman stats --plain
```

`caveman stats --plain` prints local token history in the terminal. The figures are estimates. Unknown prices stay blank rather than becoming a made-up zero. The accounting rules are in [stats accounting](technical/stats-accounting.md).

`caveman learn` reads agent history already on disk and ranks where tokens go. `caveman learn implement` proposes fixes one at a time and waits for a yes before each edit. A sample of that report screen ships with the original project at [docs/assets/learn-report.png](assets/learn-report.png). The numbers in that picture are the original project's sample, marked inferred on the screen. Transformaiton.com did not re-run the report, and the picture is not a forecast.

![Caveman Learn sample screen shipped with the original project. Figures on the screen are that project's sample and are marked inferred.](assets/learn-report.png)

Start an agent you already installed:

```bash
caveman claude
caveman codex
caveman gemini
```

Turn one piece off or on:

```bash
caveman off browse
caveman on browse
```

The switches include `output`, `input`, `waste-fixes`, `routing`, `scripts`, and `browse`. `caveman off routing` stops the optional automatic model choice.

## Skills that install with Caveman

These names are the directories the installer writes. Type them as slash commands where the agent supports that (`/caveman-commit`, and so on):

`caveman`, `ultracave`, `megacave`, `caveman-commit`, `caveman-review`, `caveman-help`, `caveman-stats`, `caveman-compress`, `cavecrew`, `caveman-setup`, `caveman-discover`, `caveman-learn`, `caveman-manage`, `caveman-optimize`, `caveman-explore`, `caveman-evidence-review`, `investigate-first`, `lean-build`, `surgical-patch`, `safe-refactor`, `migration`, `verify-and-stop`.

| Skill | What you use it for |
|---|---|
| `/caveman-commit` | One-line conventional commit message. |
| `/caveman-review` | One finding per line. |
| `/caveman-compress` | Shrink a memory file such as `CLAUDE.md`, and keep a backup. This sends that file to your configured model. |
| `/caveman-stats` | Token usage for the current Claude Code session. |
| `cavecrew` | Helper agents that find, edit, and review, then report back. |
| `investigate-first`, `lean-build`, `surgical-patch`, `safe-refactor`, `migration`, `verify-and-stop` | Work patterns the agent can pick up when the task fits. |

## Privacy switches

| Goal | Command or setting |
|---|---|
| Stop CLI usage statistics | `caveman telemetry off`, or set `DO_NOT_TRACK=1` |
| Keep requests on your own provider | Do not run `caveman login`. If it is already on, `caveman off routing` stops automatic model choice. |
| Read exactly what leaves the machine | [SECURITY.md](../SECURITY.md) |

The skill and the local compressor do not send your prompt to a Caveman server. `/caveman-compress` sends the file you name to the model provider you already configured. Automatic model choice, only after you sign in and select it, sends part of the conversation to the original Caveman service, as [SECURITY.md](../SECURITY.md) describes. A request that service routes to a Caveman Cloud model goes through that service and is billed to the project there. `caveman providers cloud off` stops that path.

## Troubleshooting

| What you see | What to do |
|---|---|
| Answers are still long | Type `/caveman`. On Codex, `$caveman`. Then `/caveman status`. |
| The reply is Classical Chinese | `/megacave` is on. Type `/caveman` for short English, or `stop caveman` for ordinary English. |
| You need the full log or the full spreadsheet back | Run `caveman tools retrieve` with the handle the compressor printed. The original is on disk. |
| A number on screen looks like a promise | Read the basis. `inferred` is a local estimate. The published session costs are the original project's controlled run, linked from the [README](../README.md#published-measurements). |
| The bill did not move | Check the plan. Per-token usage can move. A flat seat, and a per-request credit, often do not. [Honest numbers](HONEST-NUMBERS.md) lists cases where the skill adds more input than it removes. |
| `caveman doctor` prints a problem | Follow the fix on that line. It prints one problem at a time. |
| You want the install gone | [Uninstall](INSTALL.md#uninstall). |

## Where to get help

Transformaiton.com supports customers using this copy.

- Website: [https://transformaiton.com/](https://transformaiton.com/)
- Email: [info@transformaiton.com](mailto:info@transformaiton.com)
- GitHub: [https://github.com/Transformaiton](https://github.com/Transformaiton)

The original authors and the project Caveman is derived from: [https://github.com/juliusbrussee/caveman](https://github.com/juliusbrussee/caveman). Transformaiton.com is not affiliated with or endorsed by them. Defects in the software are tracked at [the original issue list](https://github.com/juliusbrussee/caveman/issues).
