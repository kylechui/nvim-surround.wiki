**Warning**: Everything on this page is specific to the [`pattern-matching`
branch](https://github.com/kylechui/nvim-surround/tree/pattern-matching), and
*will not work* with the main branch!

## Table of Contents

* [The Basics](#the-basics)
  * [Modifying Defaults](#modifying-defaults)
  * [`keymaps`](#keymaps)
  * [`delimiters`](#delimiters)
    * [`add`](#add)
    * [`delete`](#delete)
    * [`change`](#change)
      * [`target`](#target)
      * [`replacement`](#replacement)
  * [`aliases`](#aliases)
  * [`move_cursor`](#move-cursor)
* [Syntax Sugar]()
* [Case Study: HTML Tags]()
* [Case Study: Function Calls]()

***

## The Basics

To configure `nvim-surround`, simply call `require("nvim-surround").setup` with
your desired configuration. This sets up your "global configuration" for the
plugin, which is enabled on all buffers.

To configure buffer-local behavior, call
`require("nvim-surround").buffer_setup`. One common use case is to run this
command in `ftplugin/[language].lua`, to have a custom setup per filetype.

Configuration for `nvim-surround` is *additive*, meaning that any configuration
you provide will be merged with the default, and the result is used. This means
that it is unnecessary to re-define all defaults in your configuration if you
just want to add one or two things. In particular, when you call
`require("nvim-surround").setup` the provided configuration overrides the
default configuration where there are conflicts, and uses them otherwise.
Furthermore, when you call `require("nvim-surround").buffer_setup` the provided
configuration overrides your global configuration where there are conflicts, and
uses them otherwise.

### Modifying Defaults

The [default
configuration](https://github.com/kylechui/nvim-surround/blob/pattern-matching/lua/nvim-surround/config.lua)
gives a list of the provided defaults. To override any of the given defaults,
replace the corresponding value. To disable any of the provided defaults, set
the corresponding value to `false`. For example, the following configuration
disables `b` and `B` as aliases, and uses them to add LaTeX-style braces instead
of their defaults.

```lua
require("nvim-surround").setup({
    delimiters = {
        ["b"] = {
            add = function()
                return { { "\\left(" }, { "\\right)" } }
            end,
        },
        ["B"] = {
            add = function()
                return { { "\\left{" }, { "\\right}" } }
            end,
        },
    },
    aliases = {
        ["b"] = false,
        ["B"] = false,
    },
})
```

### `keymaps`

The values of this table are strings or `false`. If a string, then that string
is the prefix to trigger a certain action. If `false`, then the keymap is
disabled.

### `delimiters`

This table contains the definitions for all the various surround actions. Each
key must be a string of *exactly one character*, and maps to a table with the
following three (optional) keys.

The one exception to this rule is the key `invalid_key_behavior`, which defines
what behavior is exhibited when a key doesn't exist, i.e. throw an error, do
nothing, or something else entirely. TODO: Find a better place to explain this,
restructure code to accept functions instead of just Lua patterns.

#### `add`

The value of this key is always a function that returns the delimiter pair that
is used when adding a new surround to the buffer (via `insert`/`normal`/`visual`
or any of their variants).

**Note**: `nvim-surround` uses the idea that tables of strings denote multi-line
strings. Delimiters are pairs of tables of strings, with the first element
denoting the left delimiter, and the second element denoting the right.

While these delimiter pairs can be static, anything can be run in these
functions. User input, the current buffer's contents, and even Tree-sitter
queries are all fair game to be used when determining the delimiter pair.

#### `find`

The value of this optional key is a string that is interpreted as a [Lua
pattern](https://www.lua.org/manual/5.4/manual.html#6.4.1), and is used to find
the selection that includes the delimiter pair to be modified. If it is omitted,
then `nvim-surround` defaults to using the `a[char]` text-object to find the
selection. For example, when modifying parentheses, the `a)` text-object already
exists, so the `find` key is omitted.

```lua
find = "[%w_]+%b()"
```

#### `delete`

The value of this optional key is a string that is interpreted as a [Lua
pattern](https://www.lua.org/manual/5.4/manual.html#6.4.1), and is used to
narrow down the found selection to the selections to be deleted. The way this is
done is via match groups, where match groups determine what the left and right
delimiters are. However, due to quirks of the Lua language, **four** match
groups are needed:

* The match group containing the left delimiter
* An empty match group `()` *immediately following* the first group
* The match group containing the right delimiter
* An empty match group `()` *immediately following* the second group

If this key is omitted, then the delimiter pair is assumed to exist at the ends
of the selection, and the length of the pair given in the `add` key is used to
discern the selections. For example, the `]` surround omits the `delete` key,
the length of both `[` and `]` is 1, so the first and last characters get
deleted.

#### `change`

The `change` key holds a table that contains two keys, `target` and
`replacement`. If this key is omitted, then the delimiter pair is assumed to
exist at the ends of the selection, and is deleted. The user is then queried for
a second character, which is used to add a new delimiter pair at the old
locations.

##### `target`

Like `delete`, the value of this key is a string that is interpreted as a [Lua
pattern](https://www.lua.org/manual/5.4/manual.html#6.4.1), and is used to
narrow down the found selection to the selections to be changed. Again, you must
provide all four match groups, two for the selections and two empty groups. This
is explicitly a different string from the `delete` key, since it is often the
case that deleting and changing surrounding pairs affect two different
selections. For example, deleting a function call includes the parentheses, but
changing (renaming) it does not.

##### `replacement`

Like `add`, the value of this optional key is a function that returns the
delimiter pair that is used when adding a new surround to the buffer. If this
key is provided, then the user is *not* queried for another character, and this
function is used to replace the deleted delimiters. If it is omitted, then the
`add` key for a user-queried character is used to provide the replacement.

### `aliases`

TODO

## Syntax Sugar

TODO: This section should just go over the "translation layer", which I have yet
to write

## Case Study

TODO: More detailed examples going into the quirks of how HTML tags/function
calls work
