# dotfiles

Personal dotfiles managed with [GNU Stow](https://www.gnu.org/software/stow/).

## Dependencies

Install Git, GNU Stow, Fish, tmux, Vim, zoxide, Starship, GitHub CLI and
mise before using their packages. Omarchy includes mise. See the
[Node security guide](docs/node-security.md) for optional package safeguards.

Optional applications
- [VS Code](https://code.visualstudio.com/)
- [Zed](https://zed.dev/)
- [Claude Code](https://claude.ai/code)
- [OpenCode](https://opencode.ai)
- [Herdr](https://herdr.dev) (required for the `herdr` package and agent integrations)

## Installation

Choose the packages you use. On an existing machine, preview changes with
`stow -n -v -t ~ agents`. If an old skill folder conflicts with a link, move
it outside the skills directory and keep any local edits.

```sh
# Clone
git clone https://github.com/adamcbrewer/dotfiles.git ~/localhost/dotfiles
cd ~/localhost/dotfiles

# Keep configuration and skill directories outside the checkout
mkdir -p ~/.agents/skills ~/.codex ~/.claude ~/.config/{opencode,fish,gh,herdr,hypr,omarchy}

# Link the packages you use
stow -t ~ git tmux vim starship bin node mise vscode zed opencode
stow -t ~ agents

# Keep generated Fish, GitHub CLI, Herdr, Omarchy, and Hyprland state outside the repository
stow --no-folding -t ~ fish gh herdr

# Share shell settings; plugins are stowed from the private omarchy-plugins repo
stow --no-folding -t ~ omarchy

# Shared Hyprland overrides
stow --no-folding -t ~ hypr
```

For machine-specific input settings, choose the matching package in
[Omarchy and Hyprland](#omarchy-and-hyprland).

## Post-Install Setup

### Fish Shell

```sh
# Set as default shell
chsh -s /usr/bin/fish

# Install fisher (plugin manager)
fish -c "curl -sL https://raw.githubusercontent.com/jorgebucaran/fisher/main/functions/fisher.fish | source && fisher install jorgebucaran/fisher"

# Install plugins from fish_plugins manifest
fish -c "fisher update"
```

### Tmux

```sh
# Install TPM (plugin manager)
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

# Start tmux, then press: prefix + I (Ctrl-s + I) to install plugins
```

### Git

```sh
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

SSH commit signing is enabled globally. On each machine, reuse an existing SSH key
or [generate one and add it to your SSH agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).
The private key must be available through the agent. Set the public-key path in
the machine-local config, adjusting the filename for that machine:

```sh
git config --file ~/.gitconfig.local user.signingkey ~/.ssh/id_ed25519.pub
```

The shared `.gitconfig` explicitly includes `~/.gitconfig.local`; this local file
stays outside the dotfiles repository. Keep private keys out of Git too, following
the [secrets guidance](https://github.com/lirantal/npm-security-best-practices#9-no-plaintext-secrets-in-env-files).

Add the public key in [GitHub's SSH key settings](https://github.com/settings/keys)
with **Signing Key** selected, even if it is already registered for authentication.
See [GitHub's instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

Confirm Git reads the machine-local setting:

```sh
git config --show-origin --get user.signingkey
```

### Node Security

See [`docs/node-security.md`](docs/node-security.md) for npm, pnpm, Bun, aube, Yarn, and mise supply-chain hardening defaults. The policy follows [npm Security Best Practices](https://github.com/lirantal/npm-security-best-practices).

If `stow -t ~ node` reports conflicts, move existing package-manager config files aside first and preserve any auth tokens outside this repo. Do not use `stow --adopt` on token-bearing npm/pnpm config files.

### Mise

Install the globally configured tools after stowing `mise` and `node` (which also supplies aube's strict dependency cooldown):

```sh
mise install
```

Automatic tool installation is disabled, and the local default is a 7-day release cooldown. Omarchy-managed tools explicitly override that cooldown to zero; Claude, Codex and OpenCode also check for updates when launched, at most once every four hours. Paranoid mode requires reviewed project configs to be explicitly trusted again after changes. Project `mise.toml` files belong in their projects. Keep machine-specific `mise.local.toml` files untracked.

### VS Code Extensions (optional)

```sh
cat _nostow/vscode-ext/extensions.txt | xargs -L 1 code --install-extension
```

## Agent instructions and skills

| What you want to change | Where to edit |
| --- | --- |
| Personal preferences across Codex, Claude Code and OpenCode | [Shared instructions](agents/.agents/AGENTS.md) |
| Rules for working on these dotfiles | [Repository instructions](AGENTS.md) |
| Shared skills and their reference files | [Skill folders](agents/.agents/skills/) |
| OpenCode shortcuts | [Commands](opencode/.config/opencode/commands/) |

Stowing `agents` links each skill into `~/.agents/skills/`. Codex and OpenCode
use the same copy. For example, use `$redesign-from-first-principles` in Codex
or `/redesign-from-first-principles` in OpenCode.

Community skills are local copies with source links and licences. To update
one, compare the recorded revision with the proposed version, review the
changes and commit the files you want to keep.

See the [agent setup guide](docs/shared-agent-skills.md) for instruction paths,
skill invocation, [browser automation](docs/shared-agent-skills.md#local-browser-automation)
and [Herdr integration](docs/shared-agent-skills.md#herdr-and-opencode).

## Packages

| Package | Symlinks to |
|---------|-------------|
| `fish` | `~/.config/fish/{config.fish,fish_plugins}` |
| `git` | `~/.gitconfig`, `~/.editorconfig`, `~/.gitignore`, `~/.gitattributes` |
| `tmux` | `~/.tmux.conf` |
| `vim` | `~/.vimrc`, `~/.vim/` |
| `starship` | `~/.config/starship.toml` |
| `bin` | `~/.local/bin/` |
| `node` | `~/.npmrc`, `~/.yarnrc`, `~/.bunfig.toml`, `~/.config/pnpm/config.yaml`, `~/.config/aube/config.toml` |
| `mise` | `~/.config/mise/config.toml` |
| `vscode` | `~/.config/Code/User/{settings,keybindings,snippets}` |
| `zed` | `~/.config/zed/{settings,keymap,snippets}` |
| `gh` | `~/.config/gh/config.yml` |
| `browser-tools` (optional) | `~/.local/bin/agent-browser`, `~/.local/share/opencode-browser-tools/package{,-lock}.json` |
| `agents` | `~/.agents/skills/<name>/`, `~/.agents/AGENTS.md`, `~/.codex/AGENTS.md`, `~/.claude/CLAUDE.md`, `~/.config/opencode/AGENTS.md` |
| `opencode` | `~/.config/opencode/{opencode.json,cli.json,commands/,plugins/}` |
| `herdr` | `~/.config/herdr/config.toml` |
| `omarchy` | `~/.config/omarchy/shell.json`, `~/.config/omarchy/hooks/post-boot.d/10-audio-volume` |
| `hypr` | `~/.config/hypr/{hyprland.lua,looknfeel.lua}` |
| `hypr-desktop` | `~/.config/hypr/{input.lua,bindings.lua}` |
| `hypr-laptop` | `~/.config/hypr/input.lua` |

## _nostow (Reference/Backup)

Not stowed. Manual restore if needed:

| Dir | Restore Command |
|-----|-----------------|
| `fonts/` | `cp -r _nostow/fonts/* ~/.local/share/fonts/ && fc-cache -fv` |
| `gnome/` | `dconf load / < _nostow/gnome/<file>` |
| `flameshot/` | `cp _nostow/flameshot/* ~/.config/flameshot/` |
| `vscode-ext/` | See "VS Code Extensions" above |
| `bash/` | Archived, not used |
| `software/` | Reference notes |

## Theme

Catppuccin Mocha across starship and tmux.

## Omarchy And Hyprland

`hypr` owns portable Hyprland overrides. `hypr-desktop` owns the desktop's
keyboard, pointer and shortcut settings; `hypr-laptop` owns this laptop's settings. Never
stow both machine packages on one machine because they target the same
`input.lua`.
`monitors.lua` remains local and unmanaged because display layouts are
machine-specific. The `omarchy` package owns the shared `shell.json` and a
post-boot hook that sets the active audio output to 10% at login.
All personal and community plugins live in the private
[`omarchy-plugins`](https://github.com/adamcbrewer/omarchy-plugins) repository.
Its `omarchy` Stow package owns `~/.config/omarchy/plugins/` as a directory link,
so newly installed plugins land in that checkout.

Plugin IDs can remain in `shell.json` without the private repository installed:
missing plugins are not loaded, and missing bar widgets render nothing.
Hyprland's AltSwitch integration also skips loading when its file is absent.
Plugin settings can still be written into the public `shell.json`; keep tokens,
private endpoints, and customer data out of it. Credentials and generated data
belong outside both repositories. See also the
[secrets guidance](https://github.com/lirantal/npm-security-best-practices#9-no-plaintext-secrets-in-env-files).

To add the private plugins on another machine:

```sh
git clone --recurse-submodules git@github.com:adamcbrewer/omarchy-plugins.git ~/localhost/omarchy-plugins
mkdir -p ~/.config/omarchy
stow --dir="$HOME/localhost/omarchy-plugins" --simulate --verbose=2 -t ~ omarchy
stow --dir="$HOME/localhost/omarchy-plugins" -t ~ omarchy
```

Omarchy defaults under `/usr/share/omarchy`, generated state under
`~/.local/state/omarchy`, and cache data under `~/.cache/omarchy` are never
repository-owned. Keep `~/.config/hypr` and `~/.config/omarchy` as real
directories. Use `--no-folding` for this repository's `omarchy` and Hyprland
packages; use regular folding for the private plugin package.

```sh
# Inspect before applying or refreshing links
stow --simulate --verbose=2 --no-folding -t ~ omarchy
stow --simulate --verbose=2 --no-folding -t ~ hypr hypr-laptop

# Refresh this laptop's links
stow --restow --verbose=2 --no-folding -t ~ omarchy
stow --restow --verbose=2 --no-folding -t ~ hypr hypr-laptop

# Remove this laptop's links
stow --delete --verbose=2 --no-folding -t ~ omarchy
stow --delete --verbose=2 --no-folding -t ~ hypr hypr-laptop
```

When migrating from the removed `omarchy-desktop` package, remove its stale
link before stowing `omarchy`:

```sh
case "$(readlink ~/.config/omarchy/shell.json)" in
  *omarchy-desktop*) unlink ~/.config/omarchy/shell.json ;;
esac
stow --no-folding -t ~ omarchy
```

After every `omarchy update`, inspect `git status`, simulate a restow, and run
`hyprctl configerrors`. Omarchy refreshes or migrations may modify a repository
file through a leaf symlink or replace the symlink with a regular file. Review
the result before restoring links; never use `stow --adopt`.
