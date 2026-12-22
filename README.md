## tmux sessionizer
its a script that does everything awesome at all times

## Requirements
fzf and tmux

## Usage
```bash
tmux-sessionizer [<partial name of session>]
```

if you execute tmux-sessionizer without any parameters it will FZF set of default directories or ones specified in config file.

## Yanking a path

`ctrl-y` in the picker copies the highlighted candidate's **candidate path** --
the absolute directory it stands for -- to the clipboard, and closes the picker
instead of jumping to a session. A directory is its own candidate path; a live
session listed as `[TMUX] <name>` resolves to the directory that session works
in, and a mark or group member whose session is gone to the directory it names.
On a header or an empty number, which Enter does nothing on either, `ctrl-y` does
nothing and the picker stays open.

The key is `ctrl-y` rather than a bare `y` because fzf has no normal mode: a
printable key would go into the query and make any directory containing that
letter unsearchable.

The path goes to `pbcopy` where it exists, and otherwise to the tmux buffer
loaded with `-w`, which forwards it to the terminal over OSC 52. It is written
without a trailing newline, so pasting it at a prompt does not run the command.

The same thing is available as a command (the key calls `--yank-key` with the
row's path, which does the same and then closes the picker):

```bash
tmux-sessionizer --yank "$HOME/projects/thing"
tmux-sessionizer --yank "[TMUX] thing"
```

It exits non-zero, and copies nothing, if the named session no longer exists or
if no clipboard is reachable.

## Colouring sessions

Colour rules draw live sessions on a background of their own, so that the ones
that belong together are found by eye. Only sessions are coloured; a directory
never is. With no rules configured the picker looks as it always did.

A rule is one line, `<kind>:<value>:<colour>`:

| Kind | Matches a session | Example |
|---|---|---|
| `name` | whose name starts with the value, case-sensitively | `name:Acme:blue` |
| `path` | whose directory is the value, or anywhere under it | `path:~/study:orange` |

`name:Acme:blue` colours `Acme`, `Acme-api-42-login` and `Acme-api-2`, and leaves
`acme-old` and `MyAcme` plain. Write the name as the picker shows it: a session
started here from `acme.io` is called `acme_io`. A path is absolute or starts
with `~`, and a link counts as the directory it leads to. The colour starts after
the last colon, so a value may contain colons and spaces.

The colours are `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white` and
`orange`. There is no `black`: a line painted black passes for the line under the
cursor. What each one looks like is decided in one place, the
`palette` function in the script.

As soon as there are rules, the characters your query matches are underlined and
bold on every line, in place of fzf's highlight colour, so they can be read on any
of these.

When several rules match a session:

1. a `name` rule beats a `path` rule;
2. the longest name wins, and the deepest path wins;
3. of two rules with the same value, the one listed first wins.

If the winning rule names a colour that is not on the list, the line stays plain.
A line that is not a rule is skipped, so blank lines and `#` comments are fine.

Rules come from two places, and either is enough on its own:

```bash
# file: ~/.config/tmux-sessionizer/tmux-sessionizer.conf

# Static rules.
TS_COLOUR_RULES=(
    "name:Acme:blue"
    "name:Acme-api:green"
    "path:~/study:orange"
)

# A command that prints more rules, one per line. They are read after the static ones.
TS_COLOUR_RULES_COMMAND="acme-colours --all"
```

The command runs in a shell every time the picker opens, so keep it quick. Its
rules count only if it exits 0 within two seconds. If it is missing, fails, or
takes longer than that, whether it is silent or still printing, the picker says
nothing and uses the static rules alone. With `TS_LOG=file` the log says what went
wrong.

## The preview

Beside the list, the picker describes the candidate under the cursor:

- a live session: its windows by index and name, the keys `prefix+<index>` will
  take you to; under a window that is split, each of its panes and what runs in it
  (a pane running Claude Code, whose binary may be named after its version, reads
  `claude`);
- a directory in a git repo, its top or any folder inside it: the repo's branch
  and `git status --short`, of that folder's changes only;
- any other directory: what it holds.

A mark whose session is not running is described by its directory; the `Marks`
header and an empty number have nothing to describe, and the panel stays empty.

The preview takes the right 45% of the picker, and moves below the list, at half
its height, when that would leave it narrower than 40 columns.

The panel is also the sign that the feature is there: this picker lives in a
fork, and a submodule bump that dropped the preview would leave the list alone on
the screen, which is noticed before anything else is.

The same description is available as a command, which is what the picker calls:

```bash
tmux-sessionizer --preview "[TMUX] thing" ""
tmux-sessionizer --preview "$HOME/projects/thing" "$HOME/projects/thing"
```

## Marks

Marks give sessions numbers 1-9, as Harpoon does. Marked sessions are listed
first, by number, under a `Marks` header that is there only when a mark is; an
empty number between two marks is shown, so no number moves. A marked session is
not listed again below. The current session, if it holds a mark, stays in its
place, dimmed, and cannot be chosen. The picker opens with the cursor on the
first row that can be chosen, so Ctrl-f then Enter still goes somewhere.

A digit pressed on an empty search box jumps to that mark. Once something is
typed, a digit is typed like any other character, and so is a digit whose number
holds no mark.

A mark is a session name and its directory, and it outlives the session. A mark
whose session is gone is listed dimmed, by name alone; its digit, or Enter on it,
reopens the session under that name in that directory and goes there. The jump is
refused, with a message naming both directories, when the name is now a session
in another directory: a mark never lands on the wrong session. A mark whose
directory no longer exists is listed with `(missing)`, and is refused the same
way; it stays until you drop it.

## Groups

Sessions put in a named group by hand are listed together. While the search box
is empty, each group is a section under a header of its name, after the marks,
in the order the groups were made, its members in the order they joined; the
sessions in no group come after. The headers go as soon as anything is typed:
they hold nothing to search, so no query matches them.
The headers, `Marks` included, are centred in the list, so the sessions run down
the left edge with nothing in front of them. A member under its group's header
carries no other sign of its group: the header names it once, and the member is
found by its own name. A member listed under Marks, which has no header of its
group above it, carries its group's name, dimmed, before the session, and that
name is searched.

A member is listed once: under its mark if it has one, and not at all if it is
the current session. A group with nothing left to list has no header. A member
whose session is gone is listed dimmed, by name, and Enter reopens it as it does
a mark, with the same refusals.

A group may have a colour, one of blue, green, pink or cyan; its header is drawn
in it. The members' lines keep whatever their colour rules paint them.

Several sessions can be put in a group at once. `Tab` (or `Shift-Tab`) selects
a session's row, live or gone, and passes over headers and directories without
selecting them; `ctrl-t` then opens the store's group chooser for the selected
sessions, or for the session under the cursor when none is selected. The chooser
says on the status line what it did, and the picker closes. On a row that is no
session, with nothing selected, `ctrl-t` says so and the picker stays as it was.
Enter still goes to the row under the cursor alone, whatever is selected, and
the selection is kept while the list refreshes.

## The store

Marks and groups are kept by a separate store, named in the config. Unset, there
are no marks or groups and the picker is exactly as it was:

```bash
# Answers `marks list` with "<N>\t<name>\t<dir>" lines, `marks get <N>` with
# "<name>\t<dir>", `groups list` with "<group>\t<name>\t<dir>" lines (by group
# in the order they were made, then join order), `groups names` with
# "<group>[\t<colour>]" lines, and `resolve <name> <dir>` with
# the session to go to (reopened if it is gone), or a non-zero exit and the
# reason why not on stderr. `groups path` answering at all offers ctrl-t, which
# runs `groups choose <name> <dir> [<name> <dir> ...]` on the terminal.
TS_STORE_COMMAND='~/.local/bin/tmux-sessionizer-store'
```

## Session Commands
Session commands are for you to write / navigate without using tmux navigation commands.
They are meant to be used with zsh/vim/tmux remaps.

The basic idea is that you want long running commands on a per session basis.
You can start them by calling tmux-sessionizer with the -s option.  This will
start the long running session starting at window 69.  This means if you open 6
windows, it wont interfere with your way of using tmux.

### Example
tmux-sessionizer config file
```bash
# file: ~/.config/tmux-sessionizer/tmux-sessionizer.conf
TS_SESSION_COMMANDS=(opencode .)
```

There is one command which means you can call `tmux-sessionizer -s 0` only (`-s 1` is out of bounds)
This will effectively call the following command:
```bash
tmux neww -t $SESSION_NAME:69 opencode .
```

### How i use it
Here are my vim remaps for tmux-sessionizer.  C-f will do the standard
sessionizer experience but Alt+h will mimic my harpoon navigation.  C-h is
first file harpoon.  M-h is first sessionizer command.

**vim**
```lua
vim.keymap.set("n", "<C-f>", "<cmd>silent !tmux neww tmux-sessionizer<CR>")
vim.keymap.set("n", "<M-h>", "<cmd>silent !tmux neww tmux-sessionizer -s 0<CR>")
vim.keymap.set("n", "<M-t>", "<cmd>silent !tmux neww tmux-sessionizer -s 1<CR>")
vim.keymap.set("n", "<M-n>", "<cmd>silent !tmux neww tmux-sessionizer -s 2<CR>")
vim.keymap.set("n", "<M-s>", "<cmd>silent !tmux neww tmux-sessionizer -s 3<CR>")
```

**zsh**
```bash
bindkey -s ^f "tmux-sessionizer\n"
bindkey -s '\eh' "tmux-sessionizer -s 0\n"
bindkey -s '\et' "tmux-sessionizer -s 1\n"
bindkey -s '\en' "tmux-sessionizer -s 2\n"
bindkey -s '\es' "tmux-sessionizer -s 3\n"
```

**tmux**
```bash
bind-key -r f run-shell "tmux neww ~/.local/bin/tmux-sessionizer"
bind-key -r M-h run-shell "tmux neww tmux-sessionizer -s 0"
bind-key -r M-t run-shell "tmux neww tmux-sessionizer -s 1"
bind-key -r M-n run-shell "tmux neww tmux-sessionizer -s 2"
bind-key -r M-s run-shell "tmux neww tmux-sessionizer -s 3"
```

## Enable Logs
This is for debugging purposes.

```bash
# file: ~/.config/tmux-sessionizer/tmux-sessionizer.conf
TS_LOG=file # will write logs to TS_LOG_FILE. The only other value is echo, which prints them to stdout
TS_LOG_FILE=<file> # will write logs to <file> Defaults to ~/.local/share/tmux-sessionizer/tmux-sessionizer.logs
```
