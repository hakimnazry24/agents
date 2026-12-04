# agents

My personal Claude Code setup: global instructions, skills, and settings, so any laptop can be set up the same way.

## Contents

| Path | Installs to | What it is |
|---|---|---|
| `CLAUDE.md` | `~/.claude/CLAUDE.md` | Global instructions for every project |
| `settings.json` | `~/.claude/settings.json` | Model and effort, theme, plugins (e.g. `i-have-adhd`), sessions starting in Auto mode, the Concise output style, no compaction while idle, and a sound + notification when Claude finishes or needs input (macOS) |
| `skills/<name>/` | `~/.claude/skills/<name>/` | Custom skills, e.g. `learning-mode` |
| `hooks/<name>` | `~/.claude/hooks/<name>` | Hook scripts that `settings.json` runs, e.g. the `ui-preview` reminder (needs `jq`) |
| `output-styles/<name>.md` | `~/.claude/output-styles/<name>.md` | Output styles: `Concise` (the default) and `Straight to the Point` (switch with `/config` → Output style) |
| `vscode/setup-prompt.md` | not installed; paste into Claude Code | Prompt that sets up VS Code layout and Claude-chat shortcuts, one for Mac and one for Windows |

Skills synced from claude.ai (docx, pdf, deep-research, etc.) are not stored here. They appear automatically once you log in.

## Install on a new machine

```bash
git clone https://github.com/hakimnazry24/agents.git ~/coderepo/personal-agents
cd ~/coderepo/personal-agents
./install.sh
```

The script asks how to install:

- **Replace**: the repo's `CLAUDE.md`, `settings.json`, skills and hooks overwrite yours. Skills and hooks you have that aren't in the repo are kept.
- **Merge**: only adds what's missing. New settings, new `##` sections of `CLAUDE.md`, new skills and new hooks are added; where both have a value, yours wins. Needs `jq`.

It also adds `**/.claude/worktrees/` to your global git ignore, so the separate working copies Claude makes for parallel chats never show up as changes in your repos.

On Windows, run it from Git Bash. Existing files are backed up to `~/.claude/backups/` before anything changes. Restart Claude Code afterwards.

## Adding or updating something

1. Edit or add the file in this repo (new skill: `skills/<name>/SKILL.md`).
2. Commit and push.
3. On other machines: `git pull && ./install.sh`.

If you edited a file directly in `~/.claude`, copy it back into this repo before committing.
