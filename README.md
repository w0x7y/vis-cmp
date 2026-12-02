# vis-cmp

a completion menu for [vis](https://github.com/martanne/vis), like blink.cmp: as you type, it fuzzy-matches the language server's completions (through vis-lspc), paths and the buffer's words, and shows them under the cursor

on stock vis, press `<C-space>` in insert mode to pick from the same sources in `fzf` (pre-filled with the word you typed so you can keep narrowing or backspace and re-search, with matched letters and kinds in theme colors; falls back to `vis-menu` when `fzf` is missing). use its arrow keys and `<Enter>` to choose, or `<Escape>` to cancel. the automatic dropdown and docs panel use the patched build.

![the menu after typing co in lua: matched letters lit, kinds in their colors, and the picked item's docs beside it](screenshots/menu.png)

`co` in lua with lua-language-server: the matched letters lit, each kind in its theme color, and `<C-space>` showing the picked item's docs, its code highlighted

on stock vis (`<C-space>` opening `fzf` pre-filled with the word you typed, no patch needed):

![vis-cmp on stock vis: fzf completion picker with matched letters and colored kinds](screenshots/stock.png)

- sources: the file's language servers through [vis-lspc](https://git.sr.ht/~mcepl/vis-lspc) (without snippets, since vis has no snippet engine), paths after `./`, `~/`, `/` or a folder name, and the buffer's words
- opens as you type a word or a server's trigger character (`.`, `:`, `->` ...), never on a space; narrows as you type, fuzzy and smartcase, with the server's own order breaking ties
- nothing is picked at first, so `<Enter>` keeps making new lines until you pick something
- accepting replaces the word with the server's edit, applies its extra edits too (like the `#include` clangd adds), and turns a snippet into plain text with the cursor on its first stop
- the docs panel shows the item's detail and documentation, asking the server for more (`completionItem/resolve`), with code blocks highlighted by vis's lexer
- colors come from the theme: the menu takes the cursor line's background, the picked row the selection's, matched letters the function color and each kind its role's color, so any theme works

### keys

in insert mode, while the patched dropdown shows

| key                          | does                                                    |
| ---------------------------- | ------------------------------------------------------- |
| `<Tab>` / `<C-n>` / `<Down>` | pick the next item                                      |
| `<S-Tab>` / `<C-p>` / `<Up>` | pick the previous item                                  |
| `<Enter>`                    | accept the picked item, or a new line if none is picked |
| `<C-y>`                      | accept the picked item, or the first                    |
| `<C-e>`                      | close the menu until the next word                      |
| `<C-space>`                  | open the menu, or show and hide the docs                |

### install

needs vis built with lua 5.3 or later. the stock fallback uses `fzf` (or `vis-menu` if `fzf` is missing). the dropdown needs `win:text_pos` from [vis-gitsigns' patch](https://github.com/w0x7y/vis-gitsigns/blob/main/patches/text_pos.patch). on arch, [vis-plugins-w0x7y's `pkgbuild/`](https://github.com/w0x7y/vis-plugins-w0x7y/tree/main/pkgbuild) builds it, and on gentoo its [`gentoo/` overlay](https://github.com/w0x7y/vis-plugins-w0x7y/tree/main/gentoo). language servers need vis-lspc in either mode.

```sh
git clone https://github.com/w0x7y/vis-cmp ~/.config/vis/plugins/vis-cmp
```

then in `visrc.lua`, after vis-lspc, so its `<C-space>` wins:

```lua
require("plugins/vis-cmp")
```

with [vis-smartindent](https://github.com/w0x7y/vis-smartindent) loaded, `<Enter>` with nothing picked makes its indented new line

### config

```lua
local cmp = require("plugins/vis-cmp")
cmp.max_items = 10    -- rows shown at once
cmp.min_chars = 1     -- letters typed before it opens
cmp.buffer_min = 3    -- shortest buffer word offered
cmp.docs = false      -- open the docs with the menu
cmp.doc_width = 60
cmp.styles.match = "fore:#7aa4e4,bold" -- also menu, selected, text, extra, detail, or a kind: Function, Variable, ...
```

every part can be turned off:

```lua
cmp.auto = false      -- open only on <C-space>, not as you type
cmp.sources.buffer = false -- also lsp and path
cmp.details = false   -- bare names, each overload once, and no detail line atop the docs
cmp.kinds = false     -- no kind column
cmp.match = false     -- matched letters not lit
cmp.doc_code = false  -- docs' code in plain text
```

### layout

```text
init.lua   the menu: sources, typing, keys and drawing
fuzzy.lua  matching, sorting, snippets and docs text, no vis needed
```

### limits

with several cursors the menu stays closed. wide characters count as one cell when placing it, and the column sent to servers counts bytes, not UTF-16 units, so completion after non-ASCII text on a line can land off

_license: [mit](./LICENSE)_
