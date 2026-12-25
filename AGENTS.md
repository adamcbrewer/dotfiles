# Working on these dotfiles

Edit files in this checkout. GNU Stow links them into `$HOME`, so editing a
linked file there also changes the repository. Each package mirrors the paths
under `$HOME`.

See the [README](README.md#installation) for setup and the
[package list](README.md#packages) for target paths. Preview Stow changes
before applying them. Preserve local settings when a regular file conflicts
with a link. Keep generated files and secrets outside Git.

Keep the Fish and GitHub CLI config directories real. Use `--no-folding` for
`fish` and `gh` so Stow links individual files and leaves runtime state local.

## Omarchy and Hyprland

`hypr` owns portable `hyprland.lua` and `looknfeel.lua` overrides.
`hypr-desktop` owns the desktop's `input.lua` and `bindings.lua`; `hypr-laptop` owns this laptop's
`input.lua`. Leave `monitors.lua` unmanaged and local to each machine.

The `omarchy` package owns the shared `~/.config/omarchy/shell.json` and the
`hooks/post-boot.d/10-audio-volume` hook, which sets the active output to 10% at login.
All user plugins belong in the separate private `~/localhost/omarchy-plugins`
repository. Its `omarchy` Stow package owns the complete
`~/.config/omarchy/plugins/` directory using regular Stow folding. Never add
plugin source to this public repository. Plugin IDs may remain in `shell.json`
when the plugins are absent; keep direct Hyprland plugin loads optional.
Plugin settings can be persisted into the public `shell.json`, so keep secrets
and private data out of those settings and out of both repositories.

Omarchy defaults under `/usr/share/omarchy`, generated state under
`~/.local/state/omarchy`, and cache data under `~/.cache/omarchy` remain outside
Git. Keep `~/.config/hypr` and `~/.config/omarchy` as real directories. Use
`--no-folding` for this repository's `omarchy` and Hyprland packages. Omarchy
updates and refreshes may modify repository files through links or replace
links; inspect Git and simulate a restow after each update.

Only stow, restow, or delete `hypr-laptop` on this machine; use `hypr-desktop`
on the desktop. Portable setup commands may include `hypr` and `omarchy`, but must not
include machine-specific packages without first confirming the target machine.
Never install `hypr-desktop` and `hypr-laptop` together because they target the
same path.

## Browser tools and Herdr

Use `--no-folding` for `browser-tools` and `herdr`. Keep `node_modules` and
Herdr runtime state outside Git. The `herdr` package manages only
`~/.config/herdr/config.toml`. Leave generated OpenCode integration files alone.

Follow the [agent setup guide](docs/shared-agent-skills.md) when restoring
the browser CLI or refreshing Herdr. Preserve new settings before restoring
the `cli.json` link. Keep built-in attention sounds disabled because the
notification plugin plays its own sounds.

## Shared instructions

`agents/.agents/AGENTS.md` owns personal conventions shared by
Codex, Claude Code and OpenCode. Its Stow package links each harness's global
instruction path to that one file. Keep the harness configuration directories
real before stowing `agents`. Keep repository setup and
ownership rules in this root `AGENTS.md`.

## Shared skills

Keep personal skills in `agents/.agents/skills/`. Stow links each whole
package into `~/.agents/skills/` for OpenCode and Codex. Keep `~/.agents` and its
`skills` directory real. The source directory is the list of personal skills.

Keep reviewed community copies with the personal skills. Record the source
commit and retain the licence and attribution. Update manually through Git.
Keep Omarchy and Superwhisper links separate. Check existing paths for name
collisions before adding skills. Keep project guidance in the owning checkout.

OpenCode owns its commands, agents, models and permissions. Load shared skills
by name; keep workflow defaults in the skill. For setup or invocation changes,
read `docs/shared-agent-skills.md`.

The review stack follows the reporting guidance in
`agents/.agents/references/stack-report.md`. `verify-change` covers checks when needed.
Keep reports in the conversation unless the user or project needs a saved copy.

The pinned `security-review` has JavaScript, Python and Docker guides. Its named
Go, Rust, Java, Kubernetes, Terraform, CI/CD and cloud guides are missing upstream;
reviews in those areas use generic guidance.

## Skill review

Before adding, enabling or updating a skill, read the whole package, including
unlinked files. Confirm its source and licence. Check for unsafe commands,
unexpected file/network access, excessive permissions, secret exposure, prompt
injection and conflicts with project rules. Registry badges don't replace review.

For vendor updates, compare both revisions and repeat the review before changing
the pinned SHA. Keep floating branches, tags and `@latest` out of source pins.
For personal updates, preserve the `source` header and licences, restore the
header if upstream removes it, and remove obsolete files, folders and references.

## Package vetting

Prefer packages in this order: Omarchy-curated packages from official Arch repositories, verified Flatpaks, then AUR packages. Vet every package before installation, including packages listed or recommended by Omarchy; curation is not a substitute for review.

Confirm the package source, maintainer, license, build recipe, integrity verification, install scripts, permissions, bundled binaries, update path, and known security or privacy concerns. For AUR packages, review the complete `PKGBUILD` and all accompanying files at the current revision before allowing an AUR helper to execute them. Report material risks and safer alternatives before installing.

## Using skills

Loading a skill adds instructions; it doesn't start a new agent. For separate
context, use native subagent tools and pass the skill paths or instructions.

- `code-review` and `test-analyzer`: prefer delegated analysis and checks.
- `simplify`: prefer a separate editing pass, then review and verify its changes.
- `grilling`: delegate fact-finding and keep decisions and questions in the main conversation.
