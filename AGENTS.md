# Agent instructions

chezmoi-managed dotfiles, including the global agent files and the generated `/workspaces/AGENTS.md`. This file is for
agents working on this repository; it is not installed anywhere (`.chezmoiroot` is `home/`). The global instructions
that chezmoi installs as `~/AGENTS.md` are `home/AGENTS.md`.

- **Read first:** [README.md](README.md); for the remote workspace [docs/remote-workspace.md](docs/remote-workspace.md);
  for the AI workflow installers [docs/workflow/](docs/workflow/).
- **Public repository:** never put a secret, a private hostname or a private repository name in any file.
- **Tests:** `bash tests/ai/run.sh`.
- **Where a branch's state lives:** work that may outlive the session keeps its state in `docs/plans/<slug>/`, where
  `plan.md` names the branch (`branch:`), with `tasks.md` and a `handoff.md` beside it. Keep them current, commit and
  push the branch at each milestone (skill `development-lifecycle:work-state`). A change finished in one session needs
  no state file.
