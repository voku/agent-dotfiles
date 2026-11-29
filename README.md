# agent-dotfiles

**Shell dotfiles for coding agents (LLMs), in the layout of
[voku/dotfiles](https://github.com/voku/dotfiles): source one reviewed file in a
non-interactive Bash or Zsh shell and get plain, host-independent tool output.**

The source dotfiles are written by a human for a human at an interactive prompt.
This repository is the same idea for a non-interactive agent shell: the familiar
`.exports`, `.functions` and `.redpill/` files, with session settings that turn
off progress bars, color, pagers and prompts, two thin helpers that keep native
tool output independent of host configuration, and `agent_head`, which announces
truncation. Native tools stay native.

Nothing is installed, copied to `$HOME`, or loaded automatically, and
`agent_deactivate` removes everything activation added.

Part of the [Agent Loop](https://github.com/voku/agent-loop) toolchain: owns the
explicit shell execution environment; skills live in
[agent-skills](https://github.com/voku/agent-skills), workflow in agent-loop.

## Install

There is no package and no installer. Clone the repository anywhere:

```sh
git clone https://github.com/voku/agent-dotfiles.git
```

Requirements: Bash or Zsh (`.bashrc` refuses other shells), plus `git` and `rg`
for `agent_git` and `agent_rg`.

## Quickstart

Start a clean shell, source the entry point, use the helpers, deactivate:

```sh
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

Clear `BASH_ENV` yourself: Bash reads it before any profile runs. Activation
refuses (exit 2, nothing exported) if a required file is missing, a name it owns
is already defined, or `AGENT_DOTFILES_HOME` exists. See
[docs/SHELL.md](docs/SHELL.md#activate).

## What you get

| Name | What it does |
| --- | --- |
| `agent_git` | Native `git` with no pager, no color and no credential prompt |
| `agent_rg` | Native ripgrep with host ripgrep config ignored and no color |
| `agent_head [LINES]` | First N lines (default 100) of stdin, then a `TRUNCATED` notice when lines were left out |
| `agent_deactivate` | Removes the helpers and exactly the environment variables activation added |
| `.redpill/config/agent.env` | Per-tool settings (generic, Git, Composer, Node, Python, Rust) that remove progress bars, color, banners, pagers, update nags and prompts |

A setting in `agent.env` takes effect only where the host has not already
exported that name, so `env` before activation equals `env` after deactivation.
Settings never hide results, errors, warnings or exit statuses. The full list,
what is deliberately not set, and how to add one are in
[docs/SHELL.md](docs/SHELL.md).

## Layout

| Path | Role |
| --- | --- |
| `.bashrc`, `.zshrc`, `.shellrc` | Explicit entry points; resolve the checkout root and activate |
| `.exports` | `AGENT_DOTFILES_HOME`; applies the CLI settings in `.redpill/config/agent.env` |
| `.functions` | `agent_git`, `agent_rg` and `agent_head` ([contract](docs/SHELL.md)) |
| `.redpill/lib/` | Activation preflight and `agent_deactivate` |
| `.redpill/config/` | Tool configuration files (`agent.env`, `ripgreprc`, opt-in `gitignore_global` and `wgetrc`) |
| `tests/shell/` | Bashunit contracts run against real Bash and Zsh |
| `AGENTS.md` | Repository-specific safety and contribution boundary; not a shell startup file |
| `MEMORY.md` | Reviewed project guidance for contributors; not automatically sourced or installed |
| `UPSTREAM.md` | Origin and provenance of the adapted dotfiles |

## What it does not own

- **Task strategy.** `agent-dotfiles` owns deterministic, non-interactive shell
  and environment behavior, nothing else
  ([ADR 0004](docs/decisions/0004-environment-vs-task-strategy.md)). Defaults may
  remove presentation noise and host-config bleed, never change task semantics
  or hide evidence. Which search tool to use, proving a result complete,
  cross-checking and bounding output are guidance for
  [agent-skills](https://github.com/voku/agent-skills).
- **Correctness claims.** No helper claims task-level correctness or
  completeness: `agent_rg` is native ripgrep and silently skips NUL-containing
  files in recursive search. No benefit is claimed without the controlled
  evaluation in [#12](https://github.com/voku/agent-dotfiles/issues/12).
- **Your machine.** No startup-file edits, package installs, login-shell
  changes, global Git configuration, daemons, or command shadowing.
- **Workflow.** Task workflow, approvals, Learning, Recall and memory belong to
  [agent-loop](docs/AGENT_LOOP.md).
- **Skills.** This repository ships none. Skills such as `coding-simplicity`,
  `testing-best-practices`, `php-static-analysis`,
  `language-onboarding-authoring` and `project-onboarding` live in
  [voku/agent-skills](https://github.com/voku/agent-skills).

## Documentation

- [Shell environment and CLI settings](docs/SHELL.md)
- [Evaluation and friction log](docs/EVALUATION.md) (issue #12)
- [Repository layout](docs/REPOSITORY_LAYOUT.md)
- [Migration from voku/dotfiles](docs/MIGRATION.md)
- [agent-loop boundary](docs/AGENT_LOOP.md)
- [Security](docs/SECURITY.md)
- [Decisions](docs/decisions/)
- [Project memory](MEMORY.md) and [upstream provenance](UPSTREAM.md)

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

CI additionally runs ShellCheck, `bash -n` / `zsh -n` syntax checks and the
container runner (`tests/container/run.sh tests/shell --strict`); see
[`.github/workflows/test.yml`](.github/workflows/test.yml).

MIT licensed; see [CONTRIBUTING](CONTRIBUTING.md), [CODE_OF_CONDUCT](CODE_OF_CONDUCT.md),
[SUPPORT](SUPPORT.md) and [CHANGELOG](CHANGELOG.md).
