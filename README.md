# powerquery-m-for-agents

**The canonical Power Query M language reference for AI agents**: every library function
with its signature, types and the hosts that have it, plus the gotchas the documentation
doesn't tell you.

> **Status: early.** The catalogue is generated from one export, Power BI Desktop; its size
> and the build it came from are in the header of
> [`catalog.md`](plugins/powerquery-m-for-agents/skills/m-reference/generated/catalog.md), counted by the generator rather
> than typed here. Executed examples cover Text, List, Table, Number, date and time, Comparer,
> Combiner, Uri and other value-computing functions, and the language
> itself has hand-written concept pages. No second host yet.

Sibling of [dax-for-agents](https://github.com/CSalcedoDataBI/dax-for-agents), with the same
architecture: an agent reads one flat index, finds the function, and opens **one** card.

## What is different from DAX: the upstream is the engine

The DAX library was derived from `MicrosoftDocs/query-docs`, which has returned 404 since
2026-08. M does not need a documentation repo at all. `#shared` lists every function the
engine has loaded, and each one carries its documentation as metadata on its type:
description, category, examples, parameter types and return type.

So the catalogue is **exported, not scraped**:

- A function in the catalogue exists in the host it was exported from.
- Exporting several hosts (Desktop, Excel, Dataflows Gen2) and merging them gives every card
  a `hosts` field. No public document carries that.
- Regenerating means running one query in a new Desktop build.

## Does it stop invented functions?

Each question of the [bank](evals/hallucination/questions.yaml) is asked twice of the same
model: alone, and with the catalogue rows of its category (names and one-line summaries,
never the card that holds the answer). Every M library name written in the answer's code is
looked up in the catalogue; a name the engine does not have is an invention. No model judges
another. A question counts only when the model answered both times.

| Model | Questions compared | Invented, without the reference | Invented, with it |
|---|---|---|---|
| Claude Haiku 4.5 | 35 | 10 | **6** |
| Claude Sonnet 5.5 | 30 | 0 | 1 |
| Claude Opus 5.5 | 25 | 0 | 0 |
| DeepSeek V4-Pro | 33 | 5 | **2** |
| DeepSeek V4-Flash | 35 | 9 | **1** |

What the inventions look like: `BinaryFormat.BigEndian` (it is `ByteOrder.BigEndian`),
`Diagnostics.TraceLevel.Information` (it is `TraceLevel.Information`), `Thread.Sleep`,
`Splitter.FixedWidth`, `DateTime.Now`. They sit mostly in the less-written corners of the
library (BinaryFormat, Diagnostics, Type, Uri, Cube), which is where the reference helps most.
The strongest models barely invent with or without it: Sonnet 5.5 and Opus 5.5 invent nothing
on arm A, so the reference earns its keep with the smaller and cheaper ones.

Sonnet 5.5 refuses some questions outright (evaluating text as M with `Expression.Evaluate`,
waiting between web calls), Opus 5.5 refuses more still (10 of its questions are dropped for a
refusal in one or both arms), and DeepSeek V4-Pro sometimes spends its whole budget reasoning;
those questions are left out of that model's row rather than scored as zero. Arm B is given
the function rows of the question's category, not the constants (`ByteOrder.BigEndian`,
`TraceLevel.Information`), which live in their own file; several inventions above are
misspelled constants, so the "with it" column understates what the full reference gives.
Every answer is
in [`evals/hallucination/runs/`](evals/hallucination/runs/), and
`python evals/hallucination/run_ab.py --replay <file>` recounts any of them with no API call.
`scripts/check_eval_claims.py` checks this table against those files in CI.

## Skills

| Skill | For | Status |
|---|---|---|
| `m-reference` | Does it exist, what does it take and return, which hosts | ✅ Desktop export · 🚧 more hosts |

Planned, not shipped yet: `m-folding`, `m-custom-functions` and `m-iteration`. Their outlines
are in [`planned/`](planned/), outside `skills/`, so the plugin does not load them until
they have content.

Routing and conventions: [INDEX.md](INDEX.md).

## Install

```bash
/plugin marketplace add CSalcedoDataBI/powerquery-m-for-agents
/plugin install powerquery-m-for-agents@powerquery-m-for-agents
```

Needs Claude Code 2.1.142 or later: earlier versions install the plugin and load none of its
skills (`scripts/check_plugin_manifest.py`).

The plugin is the folder [`plugins/powerquery-m-for-agents/`](plugins/powerquery-m-for-agents/),
and only that folder is installed. Everything else here (`scripts/`, `lab/`, `evals/`,
`catalog/`, `docs/`) is maintainer tooling. The cards and the executed examples are packed
one file per category, a `## <Function>` section each, so the folder stays small.

## What it runs, sends and downloads

**The plugin itself runs nothing on its own.** It is the skills `m-reference` and `m-feedback`,
and nothing else: no hooks, no agents, no MCP or LSP servers (`claude plugin details` lists
those skills and zero of each). Both are Markdown that Claude reads; installing or using
them starts no process and downloads nothing.

`m-reference` sends nothing anywhere. `m-feedback` sends one thing, and only when you ask for
it: when you ask to report a gap in the reference, Claude drafts a sanitized GitHub issue, shows
you the text, and only after you approve it runs your own `gh issue create` to file it on this
public repository, under your GitHub account. Without `gh` it hands you the text to file
yourself.

The plugin's privacy policy is in [PRIVACY.md](plugins/powerquery-m-for-agents/PRIVACY.md).

The repository also holds maintainer tools. None runs unless you run it:

| Tool | Runs | Sends | Downloads |
|---|---|---|---|
| `scripts/sync_shared.py` | Python, standard library only | Nothing | Nothing. Reads `exports/*.json` (the maintainer's private exports, not in this repository), writes the plugin's `generated/` and `catalog/` |
| `scripts/export_shared.pq` | M, pasted into your own Power BI or Excel | Nothing | Nothing. Reads `#shared` |
| `scripts/*.py` | Python checks, the same ones CI runs | Nothing | Nothing |
| `lab/runner/`, `lab/shared-export/` (except `learn_links.py`) | Open Power BI Desktop on this machine; the runner evaluates the example blocks there, limited to functions that compute on values (`scripts/m_blocks.py`) | Nothing | Nothing |
| `lab/shared-export/learn_links.py` | Python, standard library only | One HEAD request per catalogue function to `https://learn.microsoft.com/en-us/powerquery-m/<function page>`, to keep only the links that answer 200. The URL names the function; nothing else is sent | Nothing but the status code |
| `lab/review/build_review.py` | Python; writes the review PBIPs (kept private, not in this repository), which you open yourself | Nothing | Nothing |
| `evals/hallucination/run_ab.py` | Python, standard library plus PyYAML | Each benchmark question to the Anthropic or DeepSeek API, with `ANTHROPIC_API_KEY` or `DEEPSEEK_API_KEY` read from the environment. `--replay` sends nothing | Nothing |
| `lab/drafting/pilot.py` | Python; writes the prompts, and turns the saved answers into example sections | Nothing | Nothing |
| `lab/drafting/run_claude.ps1` (opt-in) | A reviewer CLI you install yourself (default `claude-review`), resolved on PATH | Each prompt to the Anthropic API through that CLI, which holds the key; this repository reads no key | Nothing |
| `lab/drafting/run_dsh.ps1` (pilot, opt-in) | A Docker container with DeepSeek's `dsh` CLI | Each prompt to the DeepSeek API, with `DEEPSEEK_API_KEY` read from your Windows user environment | When the image is built: the `node:24-bookworm-slim` base image, and `@deepseek-ai/dsh` from npm at a pinned version |

## Not here

- **Modeling, partitions, TMDL, incremental refresh policy**: the `power-query` skill in
  [data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development).
- **DAX**: [dax-for-agents](https://github.com/CSalcedoDataBI/dax-for-agents).

## Checking it yourself

```bash
pip install pyyaml
python scripts/validate_skills.py
python scripts/check_plugin_manifest.py
python scripts/check_workflow_cost.py
python -m unittest discover -s scripts -t scripts
```

**Did this help you?** Tell me what worked and what did not: [open an issue](https://github.com/CSalcedoDataBI/powerquery-m-for-agents/issues/new/choose). Spanish is welcome too.

## License

MIT © CSalcedoDataBI. The one-line function and constant descriptions are Microsoft's,
from the MIT-licensed standard library of
[microsoft/vscode-powerquery](https://github.com/microsoft/vscode-powerquery): see
[THIRD_PARTY_NOTICES.md](plugins/powerquery-m-for-agents/THIRD_PARTY_NOTICES.md). The engine's own long descriptions and
examples carry no stated licence, so the cards do not quote them (#1); each card links its
Microsoft Learn page instead, when that page exists.

The raw engine exports (see [`exports/`](exports/)) keep the documentation text the engine
returns, so they do hold those long descriptions and examples: © Microsoft, kept only so
every catalogue can be regenerated from its exact input. They are the maintainer's private
working material, not part of this repository, and no card quotes those long descriptions or
examples.
