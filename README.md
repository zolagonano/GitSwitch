# GitSwitch

Manage multiple Git identities and switch between them.

## Install

```bash
git clone https://gitbub.com/zolagonano/git_switch

cd git_switch

chmod +x git_switch

cp git_switch $HOME/.local/bin
```

## Usage

```bash
git_switch add       # Adds a new identity
git_switch list      # Lists all saved identities
git_switch switch 1  # Switches to an identity with id number 1
````

Identities are stored in `~/.config/gitswitch_ids.json`. Switching only updates Git config if not in your home directory.

