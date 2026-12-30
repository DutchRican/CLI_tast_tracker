# tt — task tracker (Blood port)

A small terminal task tracker (TUI) ported to [Blood](https://blood.dev) from the original Python/Textual version.

- Data lives at `~/.task_tracker/tasks.db` (SQLite). Override the directory with `TASK_TRACKER_DIR`.
- If no DB exists yet, a legacy `tasks.json` in the same directory is imported automatically.
- One level of subtasks (a task may have subtasks; subtasks can't have subtasks).
- Fields: title, description (multi-line), tags, priority (low/med/high), due date, status (open/done), created/closed timestamps.

## Requirements

- `blood` compiler (built and tested with 0.0.28)

## Build & install

Build a standalone binary named `tt` in the project directory:

```bash
blood build -o tt       # produces ./tt (add --release for an optimized build)
./tt                    # launch the TUI
```

Or build and launch directly without installing:

```bash
blood run
```

To make `tt` available from any terminal, copy the binary onto your `PATH`:

```bash
# User-local install (no sudo needed)
mkdir -p ~/.local/bin
install -m 755 ./tt ~/.local/bin/tt

# If ~/.local/bin isn't on your PATH yet (zsh):
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
exec zsh
```

Alternatives:

```bash
# System-wide install (requires sudo, on the default macOS/Linux PATH)
sudo install -m 755 ./tt /usr/local/bin/tt

# Apple Silicon + Homebrew: /opt/homebrew/bin is already on PATH
install -m 755 ./tt /opt/homebrew/bin/tt
```

Check the install with `command -v tt`, then run `tt` from any directory.

## Verify

```bash
blood test         # run the test suite (src/*_tests.blood)
blood check        # typecheck and ownership
blood lint         # soundness, style and dead-code lints
```

Tests use in-memory filesystem, environment and clock layers, so they never touch `~/.task_tracker`.

## Usage

The TUI has three tabs: **Open**, **Closed**, and **Review** (with live counts). Tabs, rows, and action buttons can be clicked with the mouse, or driven with the keyboard. Press `?` at any time for the in-app shortcut overlay.

| key | action |
|-----|--------|
| `a` | add a new task (Open/Closed tabs) |
| `s` | add a subtask under the selected root task |
| `d` | mark selected task done; on the Closed tab, reopen it |
| `u` | undo the last close (reopen that task) |
| `e` | edit selected task |
| `x` | delete selected task (asks for confirmation) |
| `↑` / `↓` | move selection (scroll the Review output) |
| `PgUp` / `PgDn` | move by a page (page the Review output) |
| `Home` / `End` | first / last item |
| `←` / `→` | cycle tabs: Open → Closed → Review → Open |
| `o` / `c` / `r` | jump to Open / Closed / Review tab |
| `/` | filter tasks (title, description, tags, `#id`) |
| `t` / `p` | cycle tag / priority filter |
| `F` | clear all filters |
| `v` | cycle sort order: id → due date → priority |
| `i` | toggle the selected task's detail pane |
| `ctrl+r` | reload the store from disk |
| `?` | toggle keyboard shortcuts overlay |
| `q` / `ctrl+c` | quit |

Marking a root task done also completes its open subtasks; reopening (via `d` on Closed or `u`) does not reopen subtasks. Deleting a root task deletes its subtasks too. Closing a subtask leaves its open root visible on the Closed tab, alongside the completed subtask. Selection follows the task you just created/edited/closed where possible, and error or filter states are shown in the status line.

### Task list & detail pane

Rows are aligned into fixed-width columns with an ellipsis on overflow, so the list stays tabular:

```
   STA   ID  TITLE                                PRI     DUE         TAGS
> [ ]    1  Buy milk and other groceries…         !high  1969-01-01!  #work #home
  [ ]    2  └─ Pick oat milk                      -            -      -
```

Overdue dates end with `!` (red) and dates due today end with `*` (amber/orange warning). The full details of the selected line — untruncated title, description (up to 3 lines), tags, priority, due date, created/closed dates, and parent — appear in a pane below the list; press `i` to hide or show it, or `e` to edit the full task.

### Add / edit form

| key | action |
|-----|--------|
| `Tab` / `↓` | next field (wraps) |
| `Shift+Tab` / `↑` | previous field (wraps) |
| `←` / `→`, `Home` / `End` | move the text cursor |
| `Backspace` / `Delete` | delete before / at the cursor |
| `Enter` | advance to next field, or save on the last field |
| `Shift+Enter` | insert a newline in the description |
| `ctrl+u` | clear the current field |
| `ctrl+s` | save |
| `Esc` | cancel |

The priority field cycles through none / low / med / high with `←`, `→`, or `Space` (or type `n`, `l`, `m`, `h`, case-insensitive). The due date is prefilled with today's date in `YYYY-MM-DD` format and validated as a real calendar date; typing over a completed date starts a new value, and `ctrl+u` clears it. Title is required.

### Delete confirmation

`y` or `Enter` (or the **Yes** button) deletes the task and its subtasks; `n`, `Esc`, or **No** cancels.

### Review tab

Shows a markdown-style report of completed work for a rolling window of **3 / 6 / 12 calendar months**, grouped by month in descending order. Use `[` or `-` to narrow the window, `]` or `=` to widen it, or click the 3/6/12-month buttons. `↑` / `↓`, `PgUp` / `PgDn`, and `Home` / `End` scroll the report. Press `E` (or **Export .md**) to write `review-<months>-months.md` into the data directory.

### Data safety

- Saves and loads report failures in the status line instead of silently succeeding.
- The DB's content is fingerprinted before each save; if it changed on disk since it was loaded, saving is blocked until you press `ctrl+r` to reload.

## Project layout

All source files share the `app` namespace:

| file | contents |
|------|----------|
| `src/app.blood` | entry point (`app.main`) |
| `src/model.blood` | `Task` / `Store` types and in-memory operations |
| `src/store.blood` | SQLite persistence, legacy JSON migration, DB fingerprinting, review export |
| `src/time.blood` | timestamps and validation/formatting helpers |
| `src/review.blood` | completed-work report generation |
| `src/ui.blood` | app state, filtering/sorting, tab visibility, rendering |
| `src/input.blood` | keyboard events and message handling |
| `src/*_tests.blood` | tests |

## Notes

- Feature-parity port of the original Python CLI tracker (`/Users/paul/projects/python/cli_task_tracker`), plus search, filters, sorting, undo, and review export.
- Storage uses SQLite (`tasks.db`) via Blood's `bsqlite` package, with the same schema/data model as the original.
- Built with Blood's `tui` and `terminal` packages.
