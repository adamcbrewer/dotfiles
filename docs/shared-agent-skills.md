# Shared agent skills

Follow the [dotfiles setup](../AGENTS.md#stow-commands). The `agents` Stow
package shares global instructions with Claude Code. Its skill links use
`~/.agents/skills/`, and the package leaves Claude Code's skill directory alone.

## Invocation policy

For a shared skill that should run only on explicit invocation, set both
`policy.allow_implicit_invocation: false` in `agents/openai.yaml` and
`disable-model-invocation: true` in `SKILL.md`. If a skill should respond to an
ordinary request, put that trigger in its description and leave model
invocation enabled.
