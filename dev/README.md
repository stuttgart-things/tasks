# dev

Reusable [Task](https://taskfile.dev) files for local developer workflows.

## Requirements

- [`task`](https://taskfile.dev/installation/) (go-task)
- [`tmux`](https://github.com/tmux/tmux)
- [`gum`](https://github.com/charmbracelet/gum) — used for interactive prompts (choose / filter / input / confirm)

## Files

### `tmux.yaml`

Interactive tmux session manager built on `gum`. Run with `task --taskfile tmux.yaml <task>`.

| Task | Alias | What it does |
|------|-------|--------------|
| `tmux` | `t` | Smart entry point — creates a session if none exist, otherwise prompts to attach / create / kill / list. |
| `tmux-create` | `tc` | Create a new session from a preset (`custom`, `claude-code`, `k8s-ops`, `homelab`). Prompts for session name and working directory. |
| `tmux-attach` | `ta` | Fuzzy-pick an existing session to attach to. |
| `tmux-kill` | `tk` | Multi-select sessions to kill (with confirmation). |
| `tmux-list` | `tl` | Show all running sessions. |
| `tmux-project` | `tp` | One session per repo — pick a directory under `$PROJECTS_ROOT` (default `$HOME/code/stuttgart-things`) and attach/create a session named after it. |
| `tmux-vscode` | `tv` | Write `.vscode/tasks.json` in the current directory: one VS Code terminal tab (name, icon, color) per tmux session, opened on folder open. See below. |

#### Presets (`tmux-create`)

- **claude-code** — windows: `claude` (auto-runs `claude`), `shell`, `git`
- **k8s-ops** — windows: `k9s` (auto-runs `k9s`), `kubectl`, `flux` (auto-runs `flux get kustomizations -A`), `argo`
- **homelab** — windows: `main`, `proxmox`, `vault`, `logs`
- **custom** — single empty window

#### VS Code tabs (`tmux-vscode`)

VS Code Remote-SSH only brings terminal tabs back if the VS Code server is still running. After a VS Code update, a reboot or a timeout, the window reloads and the tabs are gone, even though the tmux sessions are still running. `tmux-vscode` makes the tabs declarative:

- Pick sessions (running ones + ones already in the file are listed; `+ neue Session…` adds names that don't exist yet), then pick a color and an optional start command for each.
- Start command (e.g. `claude --continue`, `k9s`, empty = plain shell): only sent when the session does **not** exist yet, e.g. after a host reboot. It is typed into the session's shell, so you land back in that shell when it exits. An existing session is only attached, so nothing starts twice. It is stored as `options.env.TMUX_START_CMD` in the task.
- Each session becomes a task (attach the session or create it) with `runOn: folderOpen`, a dedicated panel and a `terminal-tmux` icon. A group task `tmux: alle Tabs` opens all of them by hand.
- Generated entries are marked with `"detail": "tmux:<name>"`. Other tasks in `tasks.json` are kept. Re-run it to change colors or start commands, or to remove tabs (deselect them).
- One-time setup: set `"task.allowAutomaticTasks": "on"` in the user/remote settings, or click *Allow* when VS Code asks.
- Run claude, k9s and similar tools *inside* the tmux session, not directly in the tab. Only then do they survive a reload.

#### Examples

```bash
# from this directory
task --taskfile tmux.yaml t          # smart entry
task --taskfile tmux.yaml tc         # create new session
task --taskfile tmux.yaml tp         # jump to a project session
task -t /home/sthings/projects/tasks/dev/tmux.yaml tv   # in the workspace root: VS Code tabs

# or from anywhere
task -t /home/sthings/projects/tasks/dev/tmux.yaml ta
```

To use the short aliases globally, either symlink `tmux.yaml` into a directory you `cd` into often, or wrap the calls in shell functions / aliases in your `.bashrc`/`.zshrc`.

### `catchup.yaml`

Catch-up after a break: where do the running Claude Code sessions stand, and which issues in the org are new or have gone quiet? Include it remotely as `catchup` in the global Taskfile.

| Task | Alias | What it does |
|------|-------|--------------|
| `sessions` | `s` | Running Claude sessions (from `~/.claude/sessions`) plus ones ended in the last `RECENT_DAYS`: status (busy / waiting / idle / ended), tmux target or `claude --resume` command, branch, PRs with state, the last lines of the last answer. Flags one session open in two terminals. |
| `issues` | `i` | Open issues in `ORG` created in the last `DAYS`, plus open issues involving you without an update for `STALE_DAYS`. Bots and daily PR reports are left out. |
| `brief` | `b` | Both of the above sent to `claude -p` (`MODEL`, no tools, not saved as a session): state and next step per session, new issues grouped by topic with relations (duplicates, tracking issues, which session works on what), forgotten important issues, top 5 for today. Saved in `~/.cache/catchup/<date>.md`. |

Vars: `ORG` (stuttgart-things), `DAYS` (7), `STALE_DAYS` (14), `RECENT_DAYS` (4), `MODEL` (sonnet). Tokens and passwords in transcripts are masked before anything is printed or sent. Needs `gh`, `jq`, `claude`; `gum` is optional.

```yaml
# ~/Taskfile.yml
includes:
  catchup:
    taskfile: https://raw.githubusercontent.com/stuttgart-things/tasks/refs/heads/main/dev/catchup.yaml
```

### `claude.yaml`

Claude Code on a dev VM: the stuttgart-things plugins from [claude-plugins](https://github.com/stuttgart-things/claude-plugins) (skills, hooks, commands) and the tools their hooks call. Include it remotely as `claude` in the global Taskfile. A new VM gets the same through `sthings.baseos.claude_code` (plugins) and `sthings.baseos.binaries` / `sthings.baseos.golang` (tools); these tasks are for existing VMs and for checking.

| Task | What it does |
|------|--------------|
| `setup` | Adds the `MARKETPLACE` marketplace if missing (else refreshes it) and installs each plugin in `PLUGINS` that isn't installed yet. Idempotent. |
| `update` | Refreshes the marketplace and updates every installed plugin from it. |
| `doctor` | Installed plugins with version, and whether the sthings-dev hook tools are on `PATH` (`jq` required; `gofmt`, `goimports`, `kcl`, `actionlint`, `yq`, `shellcheck` optional: a missing one only skips its check). |

Vars: `MARKETPLACE` (stuttgart-things), `MARKETPLACE_REPO` (stuttgart-things/claude-plugins), `PLUGINS` ("sthings-dev labul portal"). Plugin changes apply when Claude Code starts: restart or `claude -c` afterwards. Needs `claude`, `jq`.

```yaml
# ~/Taskfile.yml
includes:
  claude:
    taskfile: https://raw.githubusercontent.com/stuttgart-things/tasks/refs/heads/main/dev/claude.yaml
```
