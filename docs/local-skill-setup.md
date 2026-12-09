# Load this checkout’s skills in Pi

This fork’s local setup uses Git and one directory symlink. The source of truth is `~/skills-obra/skills/`; `npx skills` does not manage these skills.

```text
~/.agents/skills/superpowers -> ~/skills-obra/skills
```

Pi scans `~/.agents/skills/` recursively and follows the symlink. After a Git update adds, changes, or removes a skill under `skills/`, start a new Pi session or run `/reload`. No per-skill links, Git hooks, or sync commands are needed.

To check the link:

```sh
readlink "$HOME/.agents/skills/superpowers"
```

If the link is missing and the path is unused, recreate it:

```sh
mkdir -p "$HOME/.agents/skills"
ln -s "$HOME/skills-obra/skills" "$HOME/.agents/skills/superpowers"
```

Do not add individual Superpowers links under `~/.agents/skills/` or `~/.pi/agent/skills/`, or register these skills with `npx skills`. Leave other skill sources in those directories alone. `rebase-upstream` is separate: Pi discovers it from this checkout’s `.agents/skills/` when working in the repo.

This setup is Pi-only. Claude Code was tested with the same layout and did not discover skills inside the collection symlink.
