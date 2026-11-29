# agent-dotfiles

**Your agent's shell output changes with the host: pagers, colors, progress bars, prompts, and
`head` cutting results without saying so. Source one reviewed file in a non-interactive Bash or Zsh
shell and get plain tool output with pagers, color and prompts turned off instead.**

You get:

- **No silent truncation.** `agent_head` prints `agent_head: TRUNCATED, showed N of M lines`
  whenever it leaves lines out.
- **Exact undo.** `agent_deactivate` restores the environment: `env` before activation equals `env`
  after deactivation. Activation refuses (exit 2, nothing exported) instead of overwriting a helper
  name or `AGENT_DOTFILES_HOME`; the bookkeeping variables `AGENT_DOTFILES_EXPORTED` and
  `AGENT_DOTFILES_FUNCTIONS` are not checked, so a host value for them is lost on deactivation.
- **Nothing automatic.** Nothing is installed, copied to `$HOME`, or loaded automatically. Native
  tools stay native; settings never hide results, errors, warnings or exit statuses.

> Part of [Agent Loop](https://github.com/voku/agent-loop) — a deterministic, local-first workflow for coding agents: approved Contracts, explicit next actions, evidence before "done". This package owns the explicit, non-interactive shell environment.

It uses the layout of [voku/dotfiles](https://github.com/voku/dotfiles) (`.exports`, `.functions`,
`.redpill/`), rewritten for an agent shell instead of a human prompt.

## Quickstart

There is no package and no installer. Requirements: Bash or Zsh (`.bashrc` refuses other shells),
plus `git` and `rg` for `agent_git` and `agent_rg`.

```sh
git clone https://github.com/voku/agent-dotfiles.git
env -u BASH_ENV bash --noprofile --norc      # or: zsh -f
source /absolute/path/to/agent-dotfiles/.bashrc   # .zshrc in Zsh
agent_git -C /project status --short
agent_rg -n -F -- 'function save(' /project
seq 1 5 | agent_head 3
agent_deactivate
```

Activation is silent. `agent_head` keeps the truncation visible on stdout:

```text
1
2
3
agent_head: TRUNCATED, showed 3 of 5 lines
```

Clear `BASH_ENV` yourself: Bash reads it before any profile runs. Activation refuses (exit 2,
nothing exported) if a required file is missing, a name it owns is already defined, or
`AGENT_DOTFILES_HOME` exists. See [docs/SHELL.md](docs/SHELL.md#activate).

## What you get

| Name | What it does |
| --- | --- |
| `agent_git` | Native `git` with no pager, no color and no terminal credential prompt (`GIT_TERMINAL_PROMPT=0`; a configured `GIT_ASKPASS`, `core.askPass` or credential helper still runs). Host Git config otherwise applies |
| `agent_rg` | Native ripgrep with host ripgrep config ignored and no color |
| `agent_head [LINES]` | First N lines (default 100) of stdin, then a `TRUNCATED` notice when lines were left out |
| `agent_deactivate` | Removes the helpers and exactly the environment variables activation added |
| `.redpill/config/agent.env` | Per-tool settings that remove progress bars, color, banners, pagers, update nags and prompts |

No helper claims task-level correctness: `agent_rg` is native ripgrep, and no benefit is claimed
without the controlled evaluation in [#12](https://github.com/voku/agent-dotfiles/issues/12).

## Documentation

| I want to… | Read |
| --- | --- |
| See every setting, the helper contract and what is deliberately not set | [docs/SHELL.md](docs/SHELL.md) |
| Know what this repository will never do to my machine or my task | [docs/BOUNDARIES.md](docs/BOUNDARIES.md) |
| Find my way around the files | [docs/REPOSITORY_LAYOUT.md](docs/REPOSITORY_LAYOUT.md) |
| Move over from voku/dotfiles | [docs/MIGRATION.md](docs/MIGRATION.md) |
| Use it with agent-loop | [docs/AGENT_LOOP.md](docs/AGENT_LOOP.md) |
| Check the evaluation and friction log | [docs/EVALUATION.md](docs/EVALUATION.md) |
| Report a security issue | [docs/SECURITY.md](docs/SECURITY.md) |
| Read why it is built this way | [docs/decisions/](docs/decisions/), [MEMORY.md](MEMORY.md), [UPSTREAM.md](UPSTREAM.md) |
| Contribute | [CONTRIBUTING.md](CONTRIBUTING.md), [AGENTS.md](AGENTS.md), [CHANGELOG.md](CHANGELOG.md) |
| Browse all docs | [docs/README.md](docs/README.md) |

## Part of the Agent Loop toolchain

Each package owns one concern and can be used on its own. [`voku/agent-loop`](https://github.com/voku/agent-loop) composes them into one governed workflow.

| Package | Owns |
| --- | --- |
| [agent-loop](https://github.com/voku/agent-loop) | Task Contracts, lifecycle, next actions, validation and review gates |
| [agent-kanban](https://github.com/voku/agent-kanban) | Git-native Markdown board and card semantics |
| [agent-session](https://github.com/voku/agent-session) | Per-task working memory, decisions and checkpoints |
| [agent-map](https://github.com/voku/agent-map) | Read-only repository symbol maps and typed edit plans |
| [agent-edit](https://github.com/voku/agent-edit) | Transactional, verified application of edit plans |
| [agent-graph](https://github.com/voku/agent-graph) | Deterministic SQLite graph index and runtime |
| [agent-recall-compiler](https://github.com/voku/agent-recall-compiler) | Bounded task context (Recall) and prompt recipes |
| [agent-learning](https://github.com/voku/agent-learning) | Reviewable findings, proposals and durable guidance |
| [agent-skills](https://github.com/voku/agent-skills) | Portable engineering skills for coding agents |
| [agent-ui](https://github.com/voku/agent-ui) | Local server-rendered control plane for humans |
| [agent-decision](https://github.com/voku/agent-decision) | Experimental bounded, advisory-only decision helper |
| **[agent-dotfiles](https://github.com/voku/agent-dotfiles)** | Shell dotfiles for non-interactive agent shells |

## Development

```sh
bashunit test tests/shell --strict   # Bashunit 0.50.1; needs bash, zsh, git, rg
```

CI additionally runs ShellCheck, `bash -n` / `zsh -n` syntax checks and the container runner; see
[CONTRIBUTING.md](CONTRIBUTING.md) and [`.github/workflows/test.yml`](.github/workflows/test.yml).

## License

[MIT](LICENSE). See also [CODE_OF_CONDUCT](CODE_OF_CONDUCT.md) and [SUPPORT](SUPPORT.md).
