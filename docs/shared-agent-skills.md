# Agent setup

Start with the [Stow instructions](../README.md#installation). Keep
`~/.agents/skills`, `~/.codex`, `~/.claude` and `~/.config/opencode` as real
directories. Stow links individual skills into the shared directory and
leaves Claude Code's own skill directory alone.

## Shared instructions

Edit [the shared instructions](../agents/.agents/AGENTS.md) for personal conventions shared
across projects. Stow exposes this one file at `~/.agents/AGENTS.md` and links
each tool to it.

- Codex: `~/.codex/AGENTS.md`
- Claude Code: `~/.claude/CLAUDE.md`
- OpenCode: `~/.config/opencode/AGENTS.md`

Use fresh sessions after changes. Repository-specific rules stay in each
project's root `AGENTS.md`.

These entrypoints follow the [Codex instructions documentation](https://learn.chatgpt.com/docs/agent-configuration/agents-md),
[Claude Code memory documentation](https://code.claude.com/docs/en/memory), and
[OpenCode instructions documentation](https://opencode.ai/v2/docs/instructions/).

## Invocation policy

For a shared skill that should run only on explicit invocation, set both
`policy.allow_implicit_invocation: false` in `agents/openai.yaml` and
`disable-model-invocation: true` in `SKILL.md`. If a skill should respond to an
ordinary request, put that trigger in its description and leave model
invocation enabled.

## Local browser automation

The optional `browser-tools` package pins the agent-browser CLI separately from
its skill. Run these commands from the dotfiles checkout. The install directory stays outside Git.
After reviewing the pinned package, restore it with the lockfile and lifecycle
scripts disabled, following [npm security best practices](https://github.com/lirantal/npm-security-best-practices).

```sh
stow --no-folding -t ~ browser-tools
npm ci --ignore-scripts --prefix "$HOME/.local/share/opencode-browser-tools"
```

The launcher checks the installed version against both manifests before use.
Use the local launcher even if upstream instructions suggest a global install.

## Herdr and OpenCode

Install both applications and stow `opencode` and `herdr` before running the
integration command. Use the same command to refresh it.

```sh
herdr integration install opencode
```

Herdr generates `herdr-agent-state.js`, `herdr-tui-session.js` and
`herdr-opencode/tui.js`. Keep those files out of Git. The last two are needed
for the terminal interface.

Check `~/.config/opencode/cli.json` after a refresh. If the installer replaced
the link, compare the new file with [the shared settings](../opencode/.config/opencode/cli.json).
Preserve any new settings before moving the regular file aside and restowing
`opencode`. Restart OpenCode to pick up the changes.
