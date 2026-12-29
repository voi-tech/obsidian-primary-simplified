# Contributing

Thanks for helping. Bug reports and small, focused pull requests are welcome.

## Reporting a problem

Open an [issue](https://github.com/voi-tech/obsidian-primary-simplified/issues)
with:

- your Obsidian version, theme version and platform
- light or dark mode, and Live Preview or reading view
- a short note that shows the problem, and a screenshot
- whether it also happens without other plugins and CSS snippets

Report security problems as described in [SECURITY.md](SECURITY.md), not in an
issue.

## Making a change

`theme.css` is the source: edit it directly, there is no build step for it. The
one generated part is the palette block, which comes from
`tokens/palette.tokens.json`. After editing the tokens run
`node scripts/build-palette.mjs`.

The `.mjs` scripts need Node.js and have no dependencies.

- Use Obsidian's own CSS variables and classes before adding new ones.
- Load nothing from the network: icons are embedded as data URIs.
- Avoid `!important`. It stays only where Obsidian uses `!important` itself or
  writes the value inline, with a comment that says so.
- Avoid repeating a `:has()` selector: nest the dependent rules under it.
- Keep keyboard focus, reduced motion and forced colors working.

## Checking a change

```sh
node scripts/validate-theme.mjs
node scripts/palette.mjs check
node scripts/build-palette.mjs --check
```

The validator also compares class, variable and icon names with a snapshot of
Obsidian in `scripts/obsidian-api.json`. The file is not in the repository:
create it on a Mac with Obsidian installed by running
`scripts/snapshot-obsidian-api.sh` (needs Python 3). Without it those checks are
skipped.

Then look at the result in Obsidian: light and dark, Live Preview and reading
view, a desktop window and a phone-sized one. The theme supports Obsidian 1.13
and newer.

## License

The theme is licensed under [GPL-3.0](LICENSE), and contributions are accepted
under the same license.
