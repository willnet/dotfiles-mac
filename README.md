# dotfiles-mac

macOS settings and configuration files for Apple Silicon Macs, managed with
[mise bootstrap](https://mise.jdx.dev/bootstrap.html).

## Bootstrap

Install [mise](https://mise.jdx.dev/getting-started.html) 2026.10.10 or later,
then run the following from this repository:

```sh
mise trust
```

Choose an environment as described below, then preview and apply it:

```sh
mise bootstrap --dry-run
mise bootstrap
```

Open a new login shell after applying the configuration.

`mise.toml` declares the shared setup:

- `[bootstrap.packages]` installs `curl`, `ghq`, `peco`, `git`, `gh`, `ag`, `starship`,
  Karabiner-Elements, RubyMine, VS Code, and the Moralerspace and Moralerspace HW fonts through mise's
  built-in `brew` and `brew-cask` managers. Homebrew itself is not required;
  mise is installed separately.
- `[dotfiles]` copies Git and zsh configuration files and links Claude Code,
  Codex, and GitHub Copilot instructions to the shared source in this repository.
  It also links the shared agent skills described in [Agent skills](#agent-skills).
- Line entries load the zsh configuration without replacing other startup-file
  contents or adding duplicate source lines.
- `[bootstrap.mise_shell_activate]` configures mise shims in `~/.zprofile` and
  interactive activation in `~/.zshrc`. The zsh tools file initializes Starship.
- The Homebrew shell configuration puts `opt/curl/bin` first in `PATH` so
  shells use Homebrew's curl instead of the macOS version.
- Shared zsh environment settings use `code --wait` as `EDITOR` and set
  `NPM_CONFIG_IGNORE_SCRIPTS=true` to disable npm lifecycle scripts by default.
- `[bootstrap.macos.dock]` automatically hides the Dock.
- `[[bootstrap.macos.defaults_entries]]` enables Spotlight search on
  Option (Alt) + Space while preserving other keyboard shortcuts.

The peco widgets bind `Ctrl-R` to history search and `Ctrl-]` to repository
selection. Keep this checkout in place because the instruction symlinks refer
to its files.

## Personal and work Macs

Following [this setup pattern](https://blog.shibayu36.org/entry/2026/10/13/173000),
environment files are layered on top of the shared `mise.toml`:

| File | Applies to | Contents |
| --- | --- | --- |
| `mise.toml` | Both | Shared packages, dotfiles, Dock, Spotlight shortcut, and Karabiner configuration |
| `mise.personal.toml` | Personal | Ruby for tap metadata, direnv and its zsh hook, 1Password and its SSH Agent socket, Docker Desktop, Google Chrome, Orca (AI agent development environment), and Tailscale |
| `mise.work.toml` | Work | Work-only additions and overrides (currently empty) |

On each Mac, create `.miserc.local.toml` in this repository with your selection:

```toml
env = ["personal"]
```

Use `env = ["work"]` on a work Mac. This file is ignored by Git, so the choice
stays on that Mac. After selecting it, run `mise trust` to trust the environment
file. On a personal Mac, prepare Ruby before the first preview:

```sh
mise install ruby
mise bootstrap --dry-run
mise bootstrap
```

Orca's third-party tap needs Ruby 3 or newer to evaluate its cask definition;
macOS's system Ruby is too old. The personal configuration installs a precompiled
Ruby and also installs it in a `pre-packages` hook so `mise bootstrap` works on
a fresh Mac. A dry run does not run hooks, so install Ruby explicitly before
the first preview. Check loaded files with `mise config`.

For a machine-wide selection, you can instead set the same `env` in
`~/.config/mise/miserc.local.toml`, as in the article. It affects other mise
projects too. A one-time selection is also possible:

```sh
mise -E personal install ruby
mise -E personal bootstrap --dry-run
mise -E personal bootstrap
mise -E work bootstrap --dry-run
```

Add environment-specific `[bootstrap.packages]`, `[dotfiles]`, or macOS settings
to the corresponding file. A dotfile with the same target overrides the shared
source. Keep private overrides in `mise.personal.local.toml` or
`mise.work.local.toml`, both ignored by Git.

Existing settings, including the Git identity in `config/git/config`, remain
shared. Changing environments does not uninstall packages installed previously.
It also does not remove previously applied shell settings. The personal setup
points `SSH_AUTH_SOCK` at 1Password; enable its SSH Agent in the app settings.

## Git commit signing

`config/git/config` requires SSH-signed commits but does not name a signing key,
because each Mac signs with a different key. Put the key in
`~/.config/git/config.local`, which `~/.gitconfig` includes. Bootstrap does not
manage this file, so reapplying the dotfiles keeps it. Until it exists, commits
fail because no signing key is set.

To sign with a key file on the Mac:

```ini
[user]
	signingkey = ~/.ssh/agent-signing-key
```

To sign with a key stored in 1Password:

```ini
[user]
	signingkey = ssh-ed25519 AAAA...
[gpg "ssh"]
	program = "/Applications/1Password.app/Contents/MacOS/op-ssh-sign"
```

Register the public key as a signing key on GitHub for commits to show as verified.

## Agent skills

Skills in `config/ai/skills/` are shared by Claude Code and Codex. Bootstrap
links each skill directory into `~/.codex/skills` and `~/.claude/skills`. Claude
Code reads personal skills only from its active configuration directory, so
bootstrap also links them into `~/.claude-personal/skills` and
`~/.claude-work/skills`, the `CLAUDE_CONFIG_DIR` directories used for the
personal and work accounts.

- `explain` (`/explain` in Claude Code, `$explain` in Codex) explains the topic
  just discussed in more detail as an HTML page with many diagrams and tables.
  It adds the background and, when there is a decision to make, a
  recommendation. Pass a topic or viewpoint to narrow it down.

`explain` polishes its prose with the [yomiyasu](https://github.com/nanaism/yomiyasu)
skill, which bootstrap does not install. The [skills](https://github.com/vercel-labs/skills)
CLI installs it into `~/.agents/skills`, which Codex reads, and links it into the
`skills` directory under `CLAUDE_CONFIG_DIR` (`~/.claude` when unset). Set
`CLAUDE_CONFIG_DIR` explicitly in case the shell inherited one from a Claude Code
session, then link it into the other configuration directories yourself:

```sh
CLAUDE_CONFIG_DIR="$HOME/.claude" npx skills add nanaism/yomiyasu -g -a claude-code codex
mkdir -p ~/.claude-personal/skills ~/.claude-work/skills
ln -s ~/.agents/skills/yomiyasu ~/.claude-personal/skills/yomiyasu
ln -s ~/.agents/skills/yomiyasu ~/.claude-work/skills/yomiyasu
```

## Karabiner-Elements

Bootstrap installs and enables a Complex Modification that sends `japanese_eisuu`
when you press Left Command + Space in the selected profile. On a fresh setup,
it creates a selected Default profile. Other profiles and rules are preserved.

It also enables these Simple Modifications for all devices in the selected
profile, managed in `config/karabiner/simple_modifications.json`:

- Caps Lock → Left Control
- Right Command → Japanese Kana

Mappings for the same source key are updated; other mappings and device-specific
settings are preserved.

The rule is managed in
`config/karabiner/complex_modifications/left-command-space-to-eisuu.json` and
copied to `~/.config/karabiner/assets/complex_modifications/` by bootstrap.
The bootstrap task uses macOS's `/usr/bin/ruby` to update `karabiner.json`.
Rules with the same description are updated instead of duplicated. Before the
first change to an existing configuration, it saves
`karabiner.json.bootstrap-backup`. After editing the asset, run `mise bootstrap`
again to update the enabled rule. Keep its description unchanged to identify it.

To enable or update only these modifications, run `mise run bootstrap`.

## Update and inspect

After editing the configuration, run `mise bootstrap` again. Resources that
already match are skipped. To inspect the current state:

```sh
mise bootstrap status
mise dotfiles diff
```

Apply only packages or dotfiles (including shell activation):

```sh
mise bootstrap --only packages
mise bootstrap --only dotfiles,mise-shell-activate
```

Apply one managed file:

```sh
mise dotfiles apply ~/.config/git/ignore
```

Apply only macOS preferences, then restart the Dock to reflect the change:

```sh
mise bootstrap --only macos-defaults
killall Dock
```

The Spotlight shortcut may require logging out and back in to take effect.

## Migration

`bin/dotfiles` and `Brewfile` have been replaced by `mise.toml`. Existing source
lines in `~/.zshrc` and `~/.zprofile` are reused. The updated `tools.zsh` removes
its previous mise activation, which is now managed by bootstrap.

If existing managed files differ, review `mise dotfiles diff` first. To replace
them with the repository versions, run:

```sh
mise bootstrap --force-dotfiles
```
