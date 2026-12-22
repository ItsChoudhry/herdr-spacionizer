# herdr-spacionizer

A replacement for ThePrimeagen's [tmux-sessionizer](https://github.com/ThePrimeagen/tmux-sessionizer), for [herdr](https://herdr.dev).

Press a key, fuzzy-find a project directory, and land in its herdr workspace. If there isn't one yet, it's created, rooted in that directory.

## How it works

- **Inside herdr:** focuses the workspace named after the directory, or creates it.
- **Outside herdr:** does the same, then attaches you to herdr. If the herdr server isn't running, it starts it first.
- **Restored sessions:** when herdr's server starts, it restores the workspaces you had open last time. If that happens, you're asked whether to keep them and add yours (**restore**) or start with only yours (**clean**). Esc keeps them.
- **Matching:** like tmux-sessionizer with session names, workspaces are matched by name. Picking `~/projects/api` goes to the workspace labelled `api`.

Beyond what tmux-sessionizer does, it also:

- lists directories you visit often first, ranked by [zoxide](https://github.com/ajeetdsouza/zoxide), if you have it
- previews each directory's contents in the picker
- opens in a herdr popup, or in a floating terminal from Neovim

## Dependencies

- [herdr](https://herdr.dev)
- [fzf](https://github.com/junegunn/fzf) 0.36 or newer
- [jq](https://jqlang.org)
- Optional: [zoxide](https://github.com/ajeetdsouza/zoxide) (frequent directories first) and [lsd](https://github.com/lsd-rs/lsd) (nicer preview)

To have zoxide learn the directories you `cd` into, not just the ones you pick here, add its shell hook to your shell's config. For zsh, put this at the end of `~/.zshrc`; for other shells, see [zoxide's setup instructions](https://github.com/ajeetdsouza/zoxide#installation):

```zsh
eval "$(zoxide init zsh)"
```

## Setup

### 1. Put it on your PATH

From the repo directory, make the script executable and link it into a directory on your `PATH`. herdr runs popup commands through `/bin/sh`, so it must be on the `PATH` the herdr server sees:

```sh
chmod +x herdr-spacionizer
mkdir -p ~/.local/bin
ln -s "$PWD/herdr-spacionizer" ~/.local/bin/herdr-spacionizer
```

If `~/.local/bin` isn't already on your `PATH` (check with `echo $PATH`), add it in your shell's config, then open a new terminal before starting herdr. For zsh, in `~/.zshrc`:

```zsh
export PATH="$HOME/.local/bin:$PATH"
```

### 2. Choose where to search

By default it searches the directories inside `~/projects` and `~`. To change that, copy the example config and edit it:

```sh
mkdir -p ~/.config/herdr-spacionizer
cp search-paths.example ~/.config/herdr-spacionizer/search-paths
```

Put one directory per line. Add `:N` to look N levels deep instead of 1. Lines starting with `#` are comments.

```
~/projects
~/work:2
~
```

It reads `$XDG_CONFIG_HOME/herdr-spacionizer/search-paths` if `XDG_CONFIG_HOME` is set.

### 3. Bind it in herdr

Add this to `~/.config/herdr/config.toml`, then run `herdr server reload-config`:

```toml
[[keys.command]]
key = "ctrl+f"
type = "popup"
command = "herdr-spacionizer"
width = "80%"
height = "80%"
```

herdr catches `ctrl+f` before the programs in your panes do, so you lose it for things like page-down in `less`. Use `key = "prefix+f"` to keep it.

### 4. Bind it in your shell (optional)

This lets `ctrl+f` in a plain terminal pick a directory and attach herdr there. Inside herdr, the popup binding above gets `ctrl+f` first. For zsh, in `~/.zshrc` (or the equivalent key binding for your shell):

```zsh
bindkey -s '^f' 'herdr-spacionizer\n'
```

### 5. Bind it in Neovim (optional)

This opens it in a floating terminal. Inside herdr, the popup binding gets `ctrl+f` first. Outside herdr, it sets up the workspace without attaching, because attaching would run herdr inside Neovim.

```lua
vim.keymap.set('n', '<C-f>', function()
  local buf = vim.api.nvim_create_buf(false, true)
  local w, h = math.floor(vim.o.columns * 0.8), math.floor(vim.o.lines * 0.8)
  vim.api.nvim_open_win(buf, true, {
    relative = 'editor', width = w, height = h, style = 'minimal', border = 'rounded',
    row = math.floor((vim.o.lines - h) / 2), col = math.floor((vim.o.columns - w) / 2),
  })
  vim.fn.jobstart({ 'herdr-spacionizer' }, {
    term = true,
    on_exit = function()
      if vim.api.nvim_buf_is_valid(buf) then vim.api.nvim_buf_delete(buf, { force = true }) end
    end,
  })
  vim.cmd.startinsert()
end)
```

## Usage

```sh
herdr-spacionizer         # pick a directory with fzf
herdr-spacionizer <dir>   # jump straight to <dir>
```

## License

[MIT](LICENSE)
