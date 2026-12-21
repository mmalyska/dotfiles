# Remote workspace (Kubernetes pod)

A remote workspace is a long-lived pod that runs the `dev-workstation` image and is reached over SSH. `mmalyska/home-ops` defines it. The pod has no TTY
during bootstrap, so `chezmoi init` must not prompt, and a few settings differ from a laptop or a local devcontainer. Everything
here applies only when the workspace flag is set; every other host renders exactly what it rendered before.

## The flag

`home/.chezmoi.toml.tmpl` sets `is_remote_workspace = true` at `chezmoi init` when `REMOTE_WORKSPACE` is non-empty (the
pod sets it) or `CODER=true` (a Coder agent sets it; the workspace no longer runs on Coder). It is computed on every init and never prompted.

## Non-interactive init

```sh
chezmoi init --apply --promptDefaults mmalyska/dotfiles
```

`--promptDefaults` answers every prompt with its default, so nothing waits for input: a new host gets the `core` AI profile with
Claude and Codex plugins and the git identity for that host. To answer differently without a TTY, pass flags keyed by the
prompt text, for example `--promptChoice "AI profile=minimal"`. The answers for the git name and email have no effect in a
remote workspace: its identity comes from `home/.chezmoidata/remote-workspace.yaml`. `tests/ai/lib.sh` lists the prompt
texts. A host that already has a chezmoi config is not asked again.

## What the flag changes

| Where | With the flag unset | With the flag set |
| ----- | ------------------- | ----------------- |
| `home/dot_gitconfig.tmpl`, `user.name` and `user.email` | the configured owner identity | `agent-rosie` and `353268997+agent-rosie@users.noreply.github.com` |
| `home/dot_gitconfig.tmpl`, `user.signingkey` | the owner's own public key | `remote_workspace.signing_key` from `home/.chezmoidata/remote-workspace.yaml`, when it is not empty; otherwise unchanged |
| `home/dot_gitconfig.tmpl`, `[credential "https://github.com"]` | not set | `gh auth git-credential` is the helper, so `git push` over HTTPS uses `GITHUB_TOKEN` from the environment (home-ops sets it from a Kubernetes Secret). Nothing is written to disk; the empty `helper =` line first drops any inherited helper |
| `home/.chezmoiscripts/workspace/run_onchange_after_200-clone-repos.sh.tmpl` | renders to nothing, so chezmoi skips it | clones every repository in `remote_workspace.repositories` that is missing, to `/workspaces/<name>` |
| `home/.chezmoiscripts/workspace/run_onchange_after_210-workspace-agents-md.sh.tmpl` | renders to nothing, so chezmoi skips it | writes `/workspaces/AGENTS.md` from `home/.chezmoitemplates/workspace-agents.md` and `home/.chezmoidata/workspace-inventory.yaml` (see "Workspace AGENTS.md") |
| `home/AGENTS.md` (`~/AGENTS.md`) | not managed | the one real copy of the global agent instructions for any directory: all work goes in `/workspaces`, read `/workspaces/AGENTS.md` first |
| `home/dot_codex/symlink_AGENTS.md.tmpl` (`~/.codex/AGENTS.md`) | not managed | a symlink to `~/AGENTS.md`: Codex reads its global file in every session and does not support `@` imports, but follows symlinks |
| `home/dot_claude/CLAUDE.md.tmpl` (`~/.claude/CLAUDE.md`) | not managed | one line importing `~/AGENTS.md`, so Claude Code gets the same text in any directory (its always-loaded user file is `CLAUDE.md`) |

**Signing key.** The workspace signs with `agent-rosie`'s SSH signing key (public half already in the data file), which it shares with the
other pods of that account. home-ops delivers the private half from Bitwarden as a Kubernetes Secret, and it is loaded into an in-pod `ssh-agent` by the startup script of the pod; this repository holds only the public half. Put the public key (one
line, `ssh-ed25519 AAAA…`) in `remote_workspace.signing_key`. If it is emptied the owner's own key stays, which cannot sign inside
the workspace, so commits fail loudly instead of being signed by the wrong key.

`GITHUB_TOKEN` is `agent-rosie`'s classic token and comes the same way (`cluster/apps/system/dev-workspace` in home-ops). The
workspace's own Bitwarden project must not hold a `GITHUB_TOKEN`, because the startup script would export it over this one.
To check both: `gh api user -q .login` must print `agent-rosie` and `gh api repos/<owner>/<repo>/commits/<sha> -q .commit.verification.reason` must print `valid`
for a pushed commit.

On GitHub, the workspace can push branches and open PRs where Rosie has write access. It cannot bypass rulesets
or change repository settings. Its PRs require approval from the owner or `rudi-the-brain`, subject to code-owner
requirements.

To replace the key: register the new public key on `agent-rosie`, merge it into the data file, replace the value of
`HERMES_WORKER_SIGNING_KEY` in Bitwarden, restart every pod that uses it, then run `chezmoi apply ~/.gitconfig` in the workspace.
Between the last steps git names a key that the agent does not hold, so signed commits fail until then.

**Repositories.** The list is public data (`owner/name`). The script uses `gh repo clone` (it authenticates with `GITHUB_TOKEN` for
private repositories) and falls back to `git clone` over HTTPS. A directory that already exists is never touched, and a failed
clone is reported on stderr without stopping the apply. The script re-runs when the list changes.

## Workspace AGENTS.md

`/workspaces/AGENTS.md` is the first file an agent reads in a workspace (`~/AGENTS.md` says so). It used to be a plain file on the
`/workspaces` volume that no repository tracked, so it went stale (it still named Ubuntu 24.04 and listed neither the Jetson fork nor
the permissions the workspace really has) and agents guessed. It is now generated:

- **Text:** `home/.chezmoitemplates/workspace-agents.md`: the environment, persistence, what the workspace can and cannot do, secrets
  and the working conventions. Statements that can change carry a command to check them.
- **Repositories:** one section per entry of `remote_workspace.repositories` (the clone list), with the description from
  `workspace_inventory.cloned` in `home/.chezmoidata/workspace-inventory.yaml`, plus the active repositories that are not cloned
  (`workspace_inventory.other`). Rendering fails when a cloned repository has no description, so the inventory cannot drift from the
  clone list. Write a purpose only from the repository's own README or GitHub description.
- **Applying:** the script writes the file when its content changes (`chezmoi apply`), never touches it otherwise, and replaces a
  hand edit. The first time it meets a file that it did not generate, it keeps that file as `/workspaces/AGENTS.md.pre-chezmoi`.
- **Public:** this repository is public, so the file never holds a hostname, an address, a token or a private repository name
  (`tests/ai/test_workspace_agents.sh` checks the generated text for them).

To change the file, change the template or the data and open a PR; do not edit `/workspaces/AGENTS.md`. To describe a new
repository, add it to `remote_workspace.repositories` and give it an entry under `workspace_inventory.cloned`.

## Two ways in: SSH and Paseo

Since 2026-12-21 the pod has a second container, `paseo`, that runs the Paseo daemon for the owner's chats with Claude Code and Codex (`mmalyska/home-ops`,
`docs/src/k8s/remote-dev-workspace.md`, "Paseo"; plan `docs/plans/interactive-paseo` in `mmalyska/agent-platform`). It runs as the same user on the same volumes,
so everything this repository installs applies to both ways in: `~/AGENTS.md`, `~/.claude`, `~/.codex`, the git identity and the generated
`/workspaces/AGENTS.md`. Nothing here is rendered differently for Paseo, and the container does not run `chezmoi`; apply changes from an SSH session or
from a chat, as before.

`/workspaces/AGENTS.md` tells agents what differs between the two: how to recognize a Paseo chat (`PASEO_AGENT_ID`), that only the pod starts the daemon,
what a restart does to each kind of session, and how Paseo's own worktrees (`/workspaces/.paseo-worktrees`) fit the worktree rule.

## No `.devcontainer` flow

A remote workspace serves several repositories and does not run a repository's `.devcontainer` lifecycle scripts. The clone
script therefore lives in `home/.chezmoiscripts/workspace/`, not in `devcontainer/`, so it does not depend on `is_devcontainer`
(which is true for any user named `vscode`). Per-repository setup is done by hand for now.

## Tests

`tests/ai/test_workspace_agents.sh` covers the generated `/workspaces/AGENTS.md` (written only with the flag set, one section per
repository, idempotent, replaces stale content and keeps the first hand-written copy, no hostname or token, a repository without a
description fails the render).

`tests/ai/test_remote_workspace.sh` (part of `tests/ai/run.sh`, no network, `git` and `gh` are stubs) checks that the gitconfig is
byte-identical to the existing non-remote golden files with the flag unset. The remote golden file checks Rosie's identity
and the signing key. The tests also cover repository cloning, failure reporting, ignore rules, skipping peon-ping only in
a workspace, and how `chezmoi init --promptDefaults` sets the flag without a TTY.

## peon-ping is skipped in a workspace

The `devcontainer/run_once_000-peon-ping.sh` sound-pack install needs an audio relay on the owner's host, which a pod cannot reach, so
`home/.chezmoiignore` ignores it when `is_remote_workspace` is set (in addition to the devcontainer rule). Other devcontainers keep
it. It also registers Claude Code hooks in `settings.json`; skipping the script removes that overhead from every tool call.
A home volume that already ran it keeps the installed hooks: remove them with `bash ~/.claude/hooks/peon-ping/uninstall.sh`.
