# My Zen Notes

This repository holds a Markdown notes vault and a Python CLI for parsing raw
data. Files placed in `raw/` are ignored by Git.

## Notes in Neovim

With [obsidian.nvim](https://github.com/obsidian-nvim/obsidian.nvim) configured
to use `OBSIDIAN_VAULT`, run this from the repository root:

```sh
OBSIDIAN_VAULT="$PWD" nvim inbox/welcome.md
```

The repository root is the vault. Use `:Obsidian new` to create a note in
`inbox/`, `:Obsidian today` for `daily-notes/YYYY-MM-DD.md`, and
`:Obsidian search` to search the vault. Use relative Markdown links so they also
work on GitHub. Obsidian Desktop is not required.

## Parse raw data

Install the project with [uv](https://docs.astral.sh/uv/):

```sh
uv sync --locked
```

The `parse` command reads UTF-8 input and prints formatted JSON to standard
output. It infers the input format from `.csv`, `.json`, or `.jsonl`; use
`--format` for standard input or to override the extension.

```sh
uv run --locked my-zen-notes parse raw/example.csv
uv run --locked my-zen-notes parse raw/events.jsonl > raw/events.json
uv run --locked my-zen-notes parse --format json - < raw/example.json
```

CSV becomes an array of objects keyed by header names, with field values kept as
strings. JSON Lines becomes an array with one value per non-blank line. JSON
input is reformatted without changing its top-level structure. Inputs are loaded
into memory, so this command is intended for files that fit comfortably in RAM.

## Development

```sh
uv run --locked ruff check
uv run --locked ty check --error-on-warning
uv run --locked python -m unittest discover -s tests
uv run --locked prek install
```
