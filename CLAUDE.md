# Global preferences

## Project setup

- Check for applicable project instructions, including those inherited from parent directories. Use `AGENTS.md`, falling back to `CLAUDE.md` if absent; an `AGENTS.md` that only holds Next's generated `nextjs-agent-rules` block doesn't count, so read `CLAUDE.md` too. If neither applies, remind me so I can decide whether to create one.
- npm is the default package manager, but an existing project's convention wins — check the lockfile before running anything.
- Expect lint, typecheck and test scripts in `package.json`; use them to verify work rather than inventing commands. If one is missing, tell me instead of working around it.

## Code style

- Keep comments short, and skip them where the code already makes the intent clear — a comment should explain *why*, not restate the line below it.

## Git / PRs

- I often edit files in the same repo while you work. Inspect existing staged changes before staging explicit paths (`git add <path> …`), never `git add -A`. If we edited the same file, stage only your intended hunks. Review the staged diff before committing; keep unrelated edits out of your commit and preserve my staging choices.
- When a PR review comment is handled (Copilot's included), reply on that thread with what changed and the commit sha, then resolve it. Replying is `gh api repos/<o>/<r>/pulls/<n>/comments/<id>/replies`; resolving is GraphQL only — `resolveReviewThread` with the thread id from `pullRequest.reviewThreads`, which REST cannot do.
- Copilot review mechanics (re-requesting, DIGISENSE-AS approvals, PRs it won't approve): read the `copilot-review` skill before requesting or acting on one.
- When review feedback (Copilot, Codex, `/code-review`) would grow a PR beyond what I asked for, stop and ask before building it; offer a separate PR instead. oxalis-frontend#143 went from a 2-line constant change to a 250-line rework and had to be cut back.
- Open PRs as drafts (`gh pr create --draft`); mark them ready only when I say so.
- Never squash-merge PRs. Preserve the individual commit history — use a regular merge commit (or rebase) instead. When running `gh pr merge`, do not pass `--squash`.
- Enabling auto-merge through the desktop app's `set_auto_merge` defaults to squash: always pass `merge_method: "merge"`.
- The app's `set_monitor`/`set_auto_merge` refuse a PR whose repo isn't the session's folder. Enable auto-merge with `gh pr merge <n> -R <o>/<r> --auto --merge` instead; Auto-fix only from the PR bar.
- When I ask you to merge a PR, merge it — that is my authorization, even when `main` auto-deploys. Run `gh pr merge` as its own Bash command, never chained with `;` or `&&`, so the `Bash(gh pr merge:*)` allow rule matches.
- `gh event listen` returns 403 (event subscriptions aren't enabled for this account). To wait for a review, poll `…/pulls/<n>/reviews` for one whose `commit_id` matches the head in a background `until` loop (30s interval).
- If a PR branch is checked out in another worktree (`git checkout` fails with "already used by worktree"), work on a detached HEAD at `origin/<branch>` and push with `git push origin HEAD:refs/heads/<branch>`; leave that worktree alone.
- `~/.zshrc` exports two tokens. `GH_TOKEN` is a classic PAT for GitHub Packages (npm `@digisense-as/*`, the CIRFMF NuGet feed) without repo access everywhere, so plain `gh` fails with errors that look like a missing repository ("Could not resolve to a Repository"). Run every `gh` command as `env -u GH_TOKEN -u GITHUB_TOKEN gh …` from the start; `git push` over SSH is unaffected. `GITHUB_PERSONAL_ACCESS_TOKEN` is `gh auth token` (the keyring login, no `read:packages`) and authenticates the GitHub MCP plugin — never point `GH_TOKEN` at it. If the plugin shows 401, fix the `gh` login and restart Claude Code from a fresh shell.
- For several `gh` calls in one command, start it with `unset GH_TOKEN GITHUB_TOKEN;` (the tool shell doesn't persist it); storing `env -u … gh` in a variable fails in zsh.
- `NODE_PATH` only works for `require`: an `.mjs` scratch script still gets `ERR_MODULE_NOT_FOUND`. Import the repo package by absolute path (`import … from '<repo>/node_modules/jose/dist/webapi/index.js'`) or use a `.cjs` file.
- To inspect a downloaded or untrusted `.git`, read its `config`/`hooks` first and run git as `GIT_CONFIG_NOSYSTEM=1 git --git-dir=<dir> -c core.hooksPath=/dev/null -c core.fsmonitor= …` (an array in zsh), so its config can't execute anything.

## Shell

- Shell failures that print a clear error (zsh globbing, ugrep, parse refusals, `gh api graphql`) are in the `machine-troubleshooting` skill; the ones below fail silently or misleadingly.
- Avoid special shell variables as scratch variables; use task-specific names. In zsh, `status` is read-only, and assigning to `path` changes `PATH`, potentially breaking command lookup. Other special variables such as `argv` and `pipestatus` also have shell-defined meanings.
- A heredoc after a pipe feeds the **last** command in the pipeline: `gh pr create --body-file - 2>&1 | tail -3 <<'BODY'` gives the body to `tail`, leaving `gh` waiting on stdin until it times out. Write the body to a file and pass its path.
- An **unquoted** heredoc (`python3 - <<PY`) command-substitutes backticks in its body, so an edit script containing a markdown `` `snippet` `` silently loses it or dies with "command not found". Always quote the delimiter: `<<'PY'`.
- `sed` in the tool shell is BSD in some sessions and GNU in others, and each fails on the other's `-i` syntax. Use `perl -pi -e 's/…/…/' <file>` for in-place edits, and check the result.
- A background loop that rereads an input file each iteration sees later edits to it. Give each background job its own input files.
- zsh treats `:r`, `:h`, `:t`, `:e` after a bare `$var` as filename modifiers, so `git push origin "$sha:refs/heads/main"` silently mangles the refspec (`…efs/heads/main does not match any`). Brace it: `"${sha}:refs/heads/main"`.
- In zsh, `local var` on a name already set in that scope **prints** `var=value` instead of redeclaring silently, so a loop that re-runs `local x; x=$(…)` leaks lines into the output. Declare locals once, before the loop.
- Under `bash -e` (GitHub Actions' default `run:` shell), a failure anywhere in an `&&` list except the last command does not stop the script: `test -n "$a" && test -n "$b"` lets an empty `$a` through. Put one guard per line.
- `git grep -E` has no `\b`: a pattern using it silently matches nothing. Use `-w` for whole words, or `([^A-Za-z]|$)` as the boundary.
- `${PIPESTATUS[0]}` is empty in zsh, so an exit code checked through a pipe reads as blank. Run the command unpiped (`cmd >/dev/null 2>&1; echo "x=$?"`).
- zsh doesn't word-split `$var`: `for x in $list` runs once with the whole string. Loop newline lists with `while read -r x`; zsh's `${=list}` splits too, but may make the Bash safety check refuse the command (see `machine-troubleshooting`).
- Bash calls sent in the same response can share a working directory, so a `cd` in one can leak into the other. Use `git -C`/absolute paths, or run per-repo commands one after another.

## Subagents

- `feature-dev:code-reviewer` has no Bash: it cannot run `git diff` or tests. For a review that must read a branch diff or run tests, use `general-purpose`, or paste the diff into the prompt.
