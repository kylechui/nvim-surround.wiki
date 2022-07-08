Add a mapping for surrounding the current line (`yss`):
```lua
vim.keymap.set("n", "yss", "^ysg_", { remap = true })
```