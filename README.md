# youarehere

A minimalist shell prompt showing the user, hostname, directory, and git branch.
A tiny [starship](https://github.com/starship/starship).

## Install

```bash
# Straight from GitHub:
cargo install --locked --git https://github.com/eljpsm/youarehere

# With Nix:
nix profile add github:eljpsm/youarehere

# From a clone (installs to ~/.cargo/bin):
make install
```

Prebuilt Linux binaries are on the [releases
page](https://github.com/eljpsm/youarehere/releases).

## Usage

Add to your shell config:

```bash
# .bashrc
eval "$(youarehere init bash)"

# .zshrc
eval "$(youarehere init zsh)"

# config.fish
youarehere init fish | source
```

The zsh snippet turns on `prompt_subst`, so `$(...)` in your own `RPROMPT` or in
text passed to `print -P` runs. Remove a theme such as `prompt adam1`, which
redraws its own prompt over this one.

The prompt is one line:

```text
eljpsm@laptop ~/src/github/eljpsm/youarehere (main v0.1.0)
```

Git is optional. Without it, exact tags are omitted. Branches still show, except
in a reftable repository.

## Development

Enter `nix develop`, then use the Makefile:

```bash
make test
make bench
```

## Acknowledgements

youarehere is inspired by:

- [starship](https://github.com/starship/starship)

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
