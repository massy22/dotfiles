# Personal conventions

- Commit messages: Conventional Commits in English, with a scope. Use the
  body to explain *why* when the diff does not make it obvious.
- Dotfiles are managed with chezmoi. Never edit a generated file such as
  `~/.zshrc`, `~/.tmux.conf`, or `~/.claude/settings.json` directly; edit
  the chezmoi source and apply from there.
- Environment: zsh, nvim, tmux, Ghostty on macOS.

# Commands that stop for approval

`curl`, `rm`, `mv`, `gh api`, and `git checkout` are ask rules, so any
command containing them prompts even in auto mode. Keep them for the calls
that deserve a human pause.

- Fetch public pages with WebFetch, not `curl`. Use `curl` only where it is
  needed, such as an authenticated API, and run it on its own rather than
  chained with parsing, so the prompt shows just the request.
- Read GitHub through the dedicated subcommands: `gh pr checks`,
  `gh run view --log-failed`, `gh search`, `gh pr view --comments`. Reach
  for `gh api` only for what they do not expose, such as inline review
  comments or org teams.
- Switch branches with `git switch`. The ask on `git checkout` is there for
  `git checkout -- <path>`, which discards changes.
- Do not `rm` or `mv` files you created in the scratchpad or another temp
  directory; those are cleaned up anyway. Write to the final name in the
  first place, overwrite with `>|` (`noclobber` is set), or pick a new name.
