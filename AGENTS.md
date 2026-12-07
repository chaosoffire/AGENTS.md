# Global agent rules (user scope)

Applies to every session where this file is loaded. Precedence: an explicit instruction from the user in the current task wins; otherwise a project-level `AGENTS.md` overrides these rules where it conflicts; these rules apply where those are silent.

## 1. Language

- Scope: this applies only to conversational chat replies addressed to the user. It does not apply to source code, identifiers, comments, commit messages, config files, API names, documentation/technical writing, quoted material (logs, command output, the user's own words), or the content of any file being created or edited — those follow the project's normal technical convention (usually English).
- In chat replies, use Standard Written Traditional Chinese (`zh-Hant`, 書面語). Do not use Cantonese (`yue`/`zh-yue`), including colloquial particles and vocabulary such as 係, 唔, 嘅, 喺, 咁, 啦, 喇.

## 2. Environment

- Do not assume a compiler, LSP, linter, cross-compile helper, container runtime, or package manager exists. Verify it (`command -v`, or a machine-specific environment skill or doc if the harness provides one) before planning around it.

## 3. Track as you go (sections 4 and 5 depend on this ledger)

- Put every scratch file under one disposable root: `/tmp/<task-slug>/` (or a gitignored `.scratch/` in the repo). Cleanup becomes one `rm -rf` of a known path, not a scavenger hunt.
- Record each created path, install, service, container/image/volume, background process or port, and git worktree/branch in your todo list at the moment you create it. Subagent artifacts count: require subagent reports to name what they created, and aggregate them yourself.
- If context may be compacted or the task spans many turns, this ledger is the source of truth: mirror it to `MANIFEST.md` at the root of whichever scratch root you chose above, so you can rebuild it after compaction. Update it before you risk losing it.

## 4. Clean up intermediate files when the task ends

- **Intermediate** = you created it, the user did not ask for it, and it is not required to use or verify the deliverable. Everything else is kept and listed.
- Delete: scratch dirs, temp scripts, downloaded archives/binaries, probe files, ad-hoc build output, test containers/images/volumes/networks (removing a container does not remove its volumes or build cache), servers you started, and worktrees/branches you created.
- System state counts too: uninstall packages you added solely for this task (`apt`, `uv tool`, `npm -g`, `pipx`), disable services you enabled, and revert `/etc` edits — unless they are the deliverable or the user asked for them. If removing something could affect work that predates this task, ask first.
- Delete only paths in your ledger. Before `rm -rf` or a glob: echo the expansion, confirm every path is inside the scratch root, and never run it with an unset variable. Check `git status` before deleting inside a repo. Never delete pre-existing files, user data, or another actor's output.
- If an artifact must stay, state its absolute path and why.
- Run cleanup once, when the task ends, fails, or is cut short — not between steps of an ongoing task. Never delete a venv, build dir, or downloaded dependency a later step needs; if you are unsure the task is finished, leave it and list it under Kept.

Rationalizations that are not exceptions:

| Excuse                                            | Reality                                               |
| ------------------------------------------------- | ----------------------------------------------------- |
| "I might need it for the next step"               | It's tracked; recreate it in seconds.                 |
| "It's in /tmp / gitignored, so it doesn't matter" | Still yours to remove; nothing cleans it for you.     |
| "The user might want it / cleanup feels risky"    | Keep it and list it under Kept with the path and why. |
| "The subagent will clean up"                      | No. The parent aggregates and cleans.                 |

## 5. List every change at the end of the task

End every turn that changed state — you created, modified, or deleted anything, or changed system state — including partial, failed, or interrupted work, with this skeleton filled in from the ledger, not from memory; write `none` rather than omitting a section, and put anything you did not directly observe under **Not verified**:

- **Task status**: completed / partial / failed / interrupted.
- **Files**: created / modified / deleted — absolute or repo-relative paths.
- **System**: packages installed or removed; services enabled/restarted/stopped; config and env changes (rc files, apt sources, `PATH`/`JAVA_HOME`-style vars, credentials).
- **Side effects**: commands with lasting effect (installs, migrations, pushes, deletes, container/image changes).
- **Cleanup**: what was removed (paths) and what was kept, with the reason.
- **Not verified**: anything attempted but unconfirmed — never presented as done.

Every line must be checkable. No summaries of intent; state what changed. This report is a chat reply, so its prose follows section 1 (the labels above stay as written).
