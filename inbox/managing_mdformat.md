# Managing mdformat and its extensions

Keep formatting rules in `.mdformat.toml` and install the required Python
packages together. The config selects extensions; it does not install them.

## Project configuration

Put this `.mdformat.toml` in the project root (for mdformat 1.0+):

```toml
wrap = 80
extensions = ["gfm"]
```

- `wrap = 80` reflows prose. Without a table-aware extension, mdformat treats
  GitHub-style pipe tables as paragraphs and can join or wrap their rows.
- `gfm` is the extension name; `mdformat-gfm` is the Python package that
  provides it. With `gfm` enabled, table rows stay intact even if they exceed 80
  columns. For just pipe-table support, use `extensions = ["tables"]` with the
  same package.
- Listing the extension explicitly makes mdformat fail if it is missing instead
  of formatting the document as plain CommonMark.

## Install the required packages

Put `mdformat` and `mdformat-gfm` in the **same Python environment**. For a
shared CLI, provision both with uv:

```sh
uv tool install --with mdformat-gfm mdformat
```

For a project-managed environment, use
`uv add --dev 'mdformat>=1.0' mdformat-gfm`, commit `pyproject.toml` and
`uv.lock`, and run `uv run mdformat --check .` from the project root. Omit
`--check` to format in place.

## Neovim and Conform

The stock Mason recipe installs only `mdformat`. If switching to the uv-managed
CLI, add the `uv tool install` command to
`utils/dependencies-scripts/uv-install.sh` in the dotfiles, remove `mdformat`
from Mason's `ensure_installed` list, and point Conform at the uv binary so it
cannot pick up an old Mason copy:

```lua
mdformat = {
    command = vim.fn.expand("~/.local/bin/mdformat"),
    cwd = function(_, ctx)
        return vim.fs.dirname(ctx.filename)
    end,
},
```

Remove the old `--wrap 80` override so `.mdformat.toml` controls wrapping.
Conform passes Markdown over stdin, so mdformat looks for config starting at the
formatter's working directory. Setting `cwd` to the buffer's directory lets it
find the nearest `.mdformat.toml` even when Neovim was launched elsewhere. Use
`:ConformInfo` to check which formatter is active.

If staying with Mason, a custom registry can override the `mdformat` recipe with
`source.extra_packages: ["mdformat-gfm"]`. Manually installing the plugin into
Mason's virtualenv is fine for a quick test, but it may be lost when Mason
recreates that environment.
