# imSelect

Change input engine automatically when switching between normal and insert mode.

This plugin is available in both VimScript (for Vim) and Lua (for Neovim) versions.

## Neovim (Lua) Configuration

### Basic Setup

```lua
require('imselect').setup({
  insert_engines = { '-534772732', '67372036' },
  normal_engines = { '67699721' },
  no_mappings = false  -- set to true to disable default key mappings
})
```

### Legacy VimScript Variables (also supported)

```vim
let g:imselect_insert_engines = [ '-534772732', '67372036' ]
let g:imselect_normal_engines = [ '67699721' ]
let g:imselect_no_mappings = 1
```

## Vim (VimScript) Configuration

```vim
let g:imselect_insert_engines = [ '-534772732', '67372036' ]
let g:imselect_normal_engines = [ '67699721' ]
let g:imselect_no_mappings = 1
```

`g:imselect_insert_engines` are used when switching to insert mode.
`g:imselect_no_mappings = 1` disables default key mappings.

## Default Key Mappings

Toggle imSelect on/off:

```vim
imap <C-A-I><C-A-I> <Plug>ImSelectToggle
nmap <C-A-I><C-A-I> <Plug>ImSelectToggle
```

Switch to next input engine:

```vim
imap <C-A-I><C-A-P> <Plug>ImSelectEngineNext
nmap <C-A-I><C-A-P> <Plug>ImSelectEngineNext
```

Switch to previous input engine:

```vim
imap <C-A-I><C-A-O> <Plug>ImSelectEnginePrev
nmap <C-A-I><C-A-O> <Plug>ImSelectEnginePrev
```

## Neovim Commands

The Lua version also provides user commands:

- `:ImSelectToggle` - Toggle imSelect on/off
- `:ImSelectCurrent` - Insert the current Windows input method ID in single quotes before the character under the cursor

## Functions (Neovim Lua)

```lua
local imselect = require('imselect')

-- Get the current input method ID as a string, or nil on failure
local id = imselect.get_current_engine()

-- Toggle on/off
imselect.toggle()

-- Cycle through insert mode engines
imselect.insert_select(1)  -- next
imselect.insert_select(-1) -- previous

-- Cycle through normal mode engines
imselect.normal_select(1)  -- next
imselect.normal_select(-1) -- previous
```

## Insert the current keyboard layout ID

In Neovim on Windows, leave automatic switching off and select the input method
you want to use. In your configuration, place the cursor where you want the ID.
The `|` below marks the insertion point between two spaces.

```lua
insert_engines = { | },
```

Run `:ImSelectCurrent`. For example, if the ID is `-534772732`, the line becomes

```lua
insert_engines = { '-534772732' },
```

The command adds no spaces or commas and leaves the clipboard unchanged.
Press `u` to undo the insertion. If the buffer is unmodifiable or the ID
cannot be read, the command warns you and leaves the text unchanged.
