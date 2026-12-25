## Conventions

- Use plain English following ISO 24495-1:2023. Explain unfamiliar concepts simply and define technical terms when needed.
- Keep your tone casual and friendly. Don't be obsequious or pandering.
- Correct me if I'm wrong and highlight when I'm contradicting myself or making an obvious error.

## Shared Skills

- Repository-owned skills live under `~/.agents/skills/`. Load permitted skills by name; resolve supporting paths from the loaded skill's directory.
- Apply `rewrite` to all prose. If the skill loader cannot find it, read `~/.agents/skills/rewrite/SKILL.md`. When Adam asks for My Voice, use its My Voice add-on.

## Git

- Before drafting, revising, or posting a commit message, PR, issue, or comment on an external service, load and follow the `author-git-content` skill, even when the writing arises during other work.
- Subject line: concise and specific
- Description: blank line after subject, explain what/why not how
- Branch naming: `feat/`, `fix/`, `chore/` prefixes. Include issue number if exists (e.g., `feat/123-dark-mode`).
- Ensure commits include any tickets referenced or resolved by an implementation.
- In T3 Code, when starting work in a new worktree, check `t3_worktree_status` and use `t3_worktree_handoff` instead of `git worktree add` or `worktree_create` so the thread stays bound to the worktree.

## Security

- When changing security settings or documenting new installs and setup, consult and cite https://github.com/lirantal/npm-security-best-practices.
