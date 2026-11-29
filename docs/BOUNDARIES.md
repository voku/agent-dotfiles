# What agent-dotfiles does not own

- **Task strategy.** `agent-dotfiles` owns deterministic, non-interactive shell
  and environment behavior, nothing else
  ([ADR 0004](decisions/0004-environment-vs-task-strategy.md)). Defaults may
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
  [agent-loop](AGENT_LOOP.md).
- **Skills.** This repository ships none. Skills such as `coding-simplicity`,
  `testing-best-practices`, `php-static-analysis`,
  `language-onboarding-authoring` and `project-onboarding` live in
  [voku/agent-skills](https://github.com/voku/agent-skills).

See also [ADR 0001: product boundaries](decisions/0001-product-boundaries.md).
