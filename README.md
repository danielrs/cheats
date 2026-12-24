# cheats

Personal cheatsheets for [navi](https://github.com/denisidoro/navi).

## Layout

- Top-level folders are general-purpose tools: `git/`, `go/`, `kubernetes/`, etc.
- `cloudflare/` has cheats for Cloudflare's public products and API.
- `base.cheat` has shared variables, which other cheats import with `@ base`.

## Install

Install [navi](https://github.com/denisidoro/navi#installation), then clone this repository:

```
git clone https://github.com/danielrs/cheats.git ~/.cheats
```

Add it to `~/.config/navi/config.yaml`:

```yaml
cheats:
  paths:
    - ~/.cheats
```

## Private cheats

Work cheats that can't be public go in their own repository, named `~/.cheats.<company>`, and get their own entry in `paths`:

```yaml
cheats:
  paths:
    - ~/.cheats
    - ~/.cheats.<company>
```

navi loads all paths together, so private cheats can still import shared variables with `@ base`.

## Updating

```
git -C ~/.cheats pull
```

## Notes

Some cheats use `... | tee /dev/stderr | ...` to show a step's output while still piping it to the next one. This is mostly useful when running navi outside of widget mode.
