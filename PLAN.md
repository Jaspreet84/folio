# folio: a Markdown reader for the terminal

`folio` renders Markdown files in a Mac or Linux terminal and lets you read
long documents comfortably: move by section, search, see where you are, and
see tables and diagrams laid out properly instead of as raw pipes and fences.

## Why build it

Existing tools each cover part of the job:

- **glow** (Go) looks good and has a file browser, but wide tables break badly,
  there are no diagrams, and you can't jump between sections.
- **frogmouth** (Python/Textual) has a contents sidebar and history, but no
  images or diagrams.
- **mdcat** and **md-tui** (Rust) can show images, but navigation is basic.

None of them handles wide tables, diagrams, and navigation of long documents
together. That combination is the reason for this tool.

## Stack

| Concern | Choice | Why |
|---|---|---|
| Language | Rust | One static binary for Mac and Linux; starts in under 20 ms |
| Parser | `comrak` | Full GFM tree: tables, task lists, footnotes, alerts, math, front matter |
| TUI | `ratatui` + `crossterm` | Mature, fast, works over SSH and in tmux |
| Code highlighting | `syntect` + `two-face` | bat's syntax and theme set; pure-Rust regex (no C dependency) |
| Text width | `unicode-width`, `unicode-segmentation` | CJK and emoji keep tables aligned |
| Light/dark detection | `terminal-colorsaurus` | Asks the terminal for its background color (OSC 11) |
| Snapshot tests | `insta` | Layout output is plain text, so snapshots are easy to review |

## Architecture

```
file / stdin
   │
   ▼
parse (comrak) ──► document model (src/doc.rs)
   │
   ▼
layout(doc, width, theme) ──► lines[] + index (headings, search text, source lines)
   │
   ▼
pager (ratatui): viewport, input, search, contents pane, status bars
   or
print (ANSI or plain text) when output is not a terminal
```

The key decision: layout is a pure function from (document, width, theme) to
styled lines. The pager only scrolls those lines. This makes several things
simple:

- **Resize:** run layout again and keep the reader's place by pinning the
  scroll position to a source line and an offset inside it, not to a line
  number.
- **Search and contents:** both read from the index that layout builds.
- **Tests:** the output is text, so snapshot tests and invariants ("no line is
  wider than the width") are easy to write.

Search runs over *flows*: each paragraph, table cell or code line is one flow,
with its wrapped pieces joined back together. A phrase that wraps across two
lines is still found.

Mermaid diagrams are drawn during layout, without background threads. Each
diagram has a work limit that never depends on the clock, and drawings are
cached across layouts, so resizing never draws a diagram twice. A budget
for documents with many diagrams, drawing the rest while the pager is
idle, comes later (docs/mermaid-plan.md, section 6.6). Images may still
need background work.

## Rendering rules

- **Headings:** H1 and H2 get a rule underneath; each level has its own color.
- **Paragraphs:** wrapped to the text width (100 columns until the reader
  changes it with `+`, `-` or `w`), centered on wide terminals.
- **Lists:** hanging indents, a different bullet per depth, right-aligned
  numbers, ☐/☑ for task items.
- **Code blocks:** rounded box with the language in the top border, syntax
  highlighting, long lines wrapped with a `↪` marker.
- **Tables:** the browser "auto" layout:
  1. Each column gets a minimum (longest word, capped at 20) and a maximum
     (whole cell on one line).
  2. If every column fits at its maximum, use that.
  3. Otherwise give every column its minimum and share the rest in proportion
     to how much each column wants.
  4. If the minimums still don't fit, shrink columns down to a floor of 6,
     breaking long words.
  5. If even that doesn't fit, switch to a stacked "record" view
     (`Header: value` per row).
  Rows get separators when any row wraps to more than one line.
- **Quotes and alerts:** colored left bar; GitHub alerts (`> [!NOTE]`) get a
  text label so meaning doesn't depend on color alone.
- **Links:** underlined, and clickable through OSC 8 in terminals that
  support it. Where OSC 8 isn't available (Terminal.app, the Linux console,
  GNU screen, plain-text output), the URL is shown dimmed after the text.
  Footnote references are links to their footnotes.
- **Images:** a placeholder with the alt text (real images in Phase 3).
- **Footnotes, front matter, description lists, math, HTML:** footnotes are
  listed at the end with `[n]` markers; front matter is a dim metadata block;
  math is shown as source; HTML tags are stripped and their text is kept.

## Keys

| Keys | Action |
|---|---|
| `j`/`k`, `↓`/`↑`, mouse wheel | Scroll one line |
| `space`/`f`/`PgDn`, `b`/`PgUp` | Page down / up |
| `d` / `u` | Half page down / up |
| `g`/`Home`, `G`/`End` | Top / bottom |
| `N%` (e.g. `50%`) | Jump to a percentage |
| `]]` / `[[` | Next / previous heading |
| `t` | Contents pane (open, focus, close) |
| `+` (or `=`) / `-` | Text 10 columns wider / narrower; a count multiplies it |
| `w` | Text as wide as the window, or back to the width set before |
| `Ctrl-P` | Contents pane with a filter for jumping to a heading |
| `/`, `n`/`N` | Search (smart case, live highlights, "3/17" count) |
| `Tab` / `Shift-Tab` | Focus the next / previous link, code block or diagram |
| `Enter` | Follow the focused link, or copy the focused code block or diagram source; with nothing focused, scroll one line |
| `y` | Copy the focused link, code block or diagram source |
| `s` | Switch the focused diagram between drawing and source |
| `c` | Copy what the focused diagram shows (drawing, outline or transcript) |
| `H`, `Backspace`, `Ctrl-O` / `L` | Back / forward |
| `m` + letter | Set a mark (`a`-`z` in this file, `A`-`Z` across files) |
| `'` + letter | Go to a mark; `''` goes back |
| `o` | File picker |
| `r` / `R` | Raw Markdown / reload |
| `Esc` | Clear focus and search highlights |
| `?` | Help |
| `q`, `Ctrl-C` | Quit |

A number before a motion repeats it (`5j`, `3]]`).

### Following links

- `#anchor` jumps to a heading (or footnote) in the same document.
- A relative or absolute path to a Markdown file opens it in folio, at the
  heading after `#` if there is one. A path starting with `/` that doesn't
  exist on disk is tried against the repository root, as GitHub does.
- A folder opens the file picker for that folder.
- `http`, `https` and `mailto` links open with `open` (macOS) or `xdg-open`
  (Linux).
- Anything else is refused with a message, including local files that
  aren't Markdown. This stops a document from tricking the reader into
  launching a program. `y` still copies the link.
- Clickable OSC 8 links follow the same rule, because a click goes from
  the terminal straight to the system: only web and mail links and local
  Markdown files that exist are made clickable. (Before 2026-10-27 any
  local file was, so a README could link `setup.command` and one click in
  kitty or WezTerm would run it.)

### History, marks and remembered positions

- Following a link, jumping from the contents pane, a search that moves the
  view, and opening a file from the picker all add to the back list. `H`
  goes back, `L` goes forward. The picker is part of the history.
- Each file's position is remembered when you leave it or quit, and restored
  the next time you open it, with a "Back where you left off" message.
- Positions are stored as (source line, offset) pairs, so they survive a
  different terminal width.
- Positions, marks and the text width are saved in
  `$XDG_STATE_HOME/folio/state.json`,
  otherwise `~/.local/state/folio/state.json` on Linux and
  `~/Library/Application Support/folio/state.json` on macOS.
  `FOLIO_STATE_FILE` overrides the location.
- The file keeps the 500 most recently read files. Saves merge with the file
  on disk, so two folio windows don't erase each other's positions.

### Watching

While a file is open, folio checks its modified time and size every half
second, and reloads it when either changes, keeping the reader's place.
Checking the time instead of using file-system events works on network
drives and on WSL's `/mnt/c`, where events from Windows editors don't
arrive. `--no-watch` turns it off.

### Copying

`Enter` or `y` on a code block copies it, and on a diagram they copy its
Mermaid source. On a local machine folio uses `pbcopy`, `wl-copy`, `xclip`
or `xsel`, whichever exists. Over SSH, or when none exists, it sends
OSC 52, which asks the terminal to set the clipboard. In tmux, that needs
`set -g set-clipboard on`.

The mouse is not captured, so text selection works normally. Wheel scrolling
works through the terminal's "alternate scroll" mode, which turns wheel events
into arrow keys.

## Command line

```
folio .                     # pick a Markdown file in the current folder
folio FILE                  # read a file
folio FOLDER                # pick a file in that folder
cat FILE | folio            # read from stdin
folio --paging never FILE   # print rendered output, like cat
folio --color never FILE    # no colors
folio --width 80 FILE       # set the text width for this run
folio --width full FILE     # use the whole window for this run
folio --theme light FILE    # force a theme (default: ask the terminal)
folio --no-watch FILE       # don't reload when the file changes
```

With no file and nothing piped in, folio prints its help (with examples)
instead of guessing what to show.

The file picker lists Markdown files under the folder (up to 12 levels and
5,000 files), skipping hidden files and anything `.gitignore` excludes. Each
folder's README comes first, and each file's first heading is shown beside
its name. `/` filters by name or title. When output isn't a terminal, a
folder prints its README instead.

The folder is scanned on a background thread, so the picker appears at once
(about 30 ms) and fills in as files are found, with "Scanning…" in the
header until it finishes. The scan stays on one file system (so it doesn't
wander into `/mnt/c`, network mounts or `/proc`), and skips `node_modules`,
folders marked as caches with a `CACHEDIR.TAG` file (such as Rust's
`target/`), and `~/Library` on macOS. It stops when the picker closes.

Before this change, the picker walked the whole folder before drawing:
2.6 s for `/usr` (53,000 files, 66 of them Markdown) and over 30 s for `/`,
which is why running folio with no arguments in a big folder looked frozen.

When output is not a terminal, folio prints the rendered document once.
When the document fits on one screen, it is printed instead of paged (like
`less -F`), unless `--paging always` is set.

Colors: truecolor when `COLORTERM` says so, otherwise the nearest of the 256
xterm colors. `NO_COLOR` is respected.

## Build order

1. **Core reader** (this phase): parsing, layout, pager, code highlighting,
   tables that fit and wrap, search, contents pane, resize handling, raw view,
   pipe mode, snapshot tests.
2. **Navigation** (done): OSC 8 links, a focus model (`Tab` moves between
   links and code blocks; `Enter` activates), back/forward history, a file
   picker for folders, marks, remembered positions per file, watch mode,
   copying code blocks.
3. **Rich content:** images (Kitty, iTerm2, Sixel, half-block fallback),
   Mermaid (native text renderer for flowcharts and sequence diagrams; `mmdc`
   only when installed and enabled), Graphviz, math as Unicode, a
   full-screen table viewer with frozen header and first column, folding
   sections and `<details>`. Tables and diagrams join the focus model
   (`Enter` opens them full screen). The Mermaid design, with measurements,
   the owner's decisions and its status, is in
   [docs/mermaid-plan.md](docs/mermaid-plan.md).
4. **Polish:** speed on very large files (lazy layout per block), a TOML
   config file with key remapping (moved here from Phase 2), packaging with
   `cargo-dist` (GitHub releases, Homebrew tap, static musl builds), man page
   and docs.

## Phase 1 status (2026-10-23)

Done and tested on Linux (WSL Ubuntu, tmux 3.4) and Windows:

- All rendering rules above, the keys above, pipe mode, stdin input,
  printing short documents instead of paging.
- 31 tests: unit tests, 16 layout snapshots, the width invariant at every
  width from 20 to 140, search mapping, and keeping the reader's place across
  a relayout.
- The pager was driven through tmux (`send-keys`, `capture-pane`): heading
  jumps, contents pane, Ctrl-P filter, search with live count, raw view,
  resize, help, clean exit, 256-color fallback, piped stdin.

Measured on Linux (release build):

| Case | Time |
|---|---|
| Print a document with no highlighted code | ~6 ms |
| Print a document with highlighted code | ~160 ms (loading bat's syntax set) |
| Lay out and print a 1.4 MB document (50,000 lines) | ~0.4 s |

Known gaps, to pick up in later phases:

- Loading the full syntax set costs ~150 ms. Phase 4: load a smaller set
  first, or highlight in the background (images in Phase 3 may add
  background jobs; diagrams don't use them).
- `<details>` content is always shown; folding comes in Phase 3.
- Light-theme detection and the colors were not checked on a real Mac.

## Phase 2 status (2026-10-23)

Done and tested on Linux (WSL Ubuntu, tmux 3.4) and Windows:

- OSC 8 links in the pager and in printed output. ratatui's cells can't
  hold escape sequences, so after each frame folio re-prints the visible
  link text wrapped in OSC 8, with the same characters and styles.
- Focus with `Tab`/`Shift-Tab` over links (including footnote references)
  and code blocks, shown in the footer with what `Enter` and `y` will do.
- Following links as described above, back/forward history, the file
  picker, marks `a`-`z` and `A`-`Z`, remembered positions, watching, and
  copying.
- 42 tests. New ones cover link classification (and refusals), OSC 8 and
  OSC 52 output, the state file merging with another writer, picker
  listing and titles, link and code-block targets, footnote anchors, and
  hiding inline URLs when hyperlinks are on.
- Two tmux scripts drove every new key on Linux. A capture of the raw
  terminal output (`script`) confirmed the OSC 8 sequences.

Known gaps:

- Focus is cleared when the layout changes (resize, raw view, reload).
  Fixed in Phase 3 for resize and reload: focus now stays on the same
  target, found by its content. The raw view has no targets, so it still
  clears focus.
- Tables and diagrams aren't focus targets yet (Phase 3). Diagrams are now.
- OSC 52 support varies: Terminal.app doesn't support it, and tmux needs
  `set-clipboard on`. On a local Mac, `pbcopy` is used instead.
- Not checked on a real Mac.

## Opening files from Finder (macOS, 2026-10-27)

Finder can only hand files to an app, so `folio --install-finder` builds
one on the user's Mac: `~/Applications/Folio.app`, an AppleScript applet
made with `osacompile`. It declares that it can view Markdown, so Finder
offers it under Open With, and double-click works once it is the default
app. The applet runs `folio --launch-terminal --terminal NAME FILE`, which
opens a new terminal window running `folio --paging always FILE` and
returns at once. The pager is forced because a short document would
otherwise be printed and folio would exit, and some terminals close the
window when it does (the first CI run caught this).

How it's built (code in `src/finder.rs`, `src/finder-helper.js`):

- **File types.** Two `CFBundleDocumentTypes` entries, role Viewer and rank
  Alternate: one for the `net.daringfireball.markdown` type, one for the
  extensions. Markdown is a system type only from macOS 27; before that a
  `.md` file's type depends on which apps are installed. The whole list
  is replaced, because `osacompile` can add a catch-all entry.
- **Bundle.** A bundle id (`io.github.jaspreet84.folio`), folio's version,
  and `LSUIElement` (no Dock icon). The applet's values are literals, not
  `property` variables, which a signed applet can't save.
- **Signing.** Editing `Info.plist` breaks the applet's signature, and macOS
  won't launch it, so folio makes the script read-only, clears extended
  attributes, signs ad hoc and verifies the signature. Then it registers
  the app with `lsregister -f`, and notes if that alone changed the
  default Markdown app (it has been seen to happen).
- **folio's path** is stored as invoked, not resolved through symlinks.
  For Homebrew it is the stable `<prefix>/bin/folio`, because the
  `Cellar/<version>` path disappears on upgrade.
- **Terminals.** Terminal.app and iTerm2 open a self-deleting `.command`
  file written to the per-user temporary folder (mode 0700). That avoids
  asking for permission to control the terminal. Ghostty (1.4.0 or later;
  older versions fall back to Terminal), kitty, WezTerm and Alacritty are
  started with `open -n -b <bundle id> --args …`, each path as its own
  argument. The default terminal is the one the installer runs in,
  detected from each terminal's own variables first (kitty and Alacritty
  don't set `TERM_PROGRAM`, and tmux replaces it).
- **Default app.** `--make-default` calls NSWorkspace through
  `osascript -l JavaScript`, for `.md` and `.markdown` (they can have
  different types before macOS 27). Up to macOS 26.3 the change is silent;
  from 26.4 macOS asks the user, so folio says so first and waits up to a
  minute. Without the flag, folio prints the manual steps (Get Info, Open
  with, Change All).
- **Safe replacement.** The new app is built and signed next to the old
  one (`.Folio-<pid>.app`) and only then swapped in, so a failed reinstall
  keeps the working copy. A `Folio.app` with another bundle id is never
  unregistered or removed; install refuses and suggests `--app-dir`.
- **Failures stay visible.** folio runs under a small `sh` wrapper (paths
  passed as arguments, never in the script text) that keeps the window
  open with the exit status if folio fails. Opening Folio.app itself asks
  for a file instead of scanning the home folder.
- **Uninstall** removes the app only if its bundle id is folio's.

CI (`.github/workflows/ci.yml`) runs the tests on Linux, and on macOS 15,
26 and 27 (Apple silicon, plus Intel for 15 and 26) it builds Folio.app,
checks the bundle and signature, checks that Launch Services offers it
for a `.md` file, opens a file with it as Open With does, and confirms
folio is running on that file in a new Terminal window. On macOS 15 it
also makes Folio the default and opens the file as a double-click does.

Results (2026-10-27): every check passes on macOS 15 (Apple silicon and
Intel), macOS 26 (Apple silicon) and macOS 27. **macOS 26 on Intel is
unverified.** On that runner, opening the newly installed Folio.app, or
Terminal for its `.command` file, failed at a different point in each of
three runs: once Terminal never started; twice the applet started but
never ran folio. Calculator launches there at once, and the same steps
pass on Intel macOS 15, so the cause is not known. That CI job is allowed
to fail until someone checks an Intel Mac on macOS 26 by hand.

Still to check by hand on a Mac: real Finder clicks, macOS 26 on Intel,
macOS 13 and 14 (no CI runners), a Mac without Xcode tools, the 26.4+
confirmation prompt, and terminals other than Terminal.app.

## Phase 3 status: Mermaid diagrams (2026-10-29)

Merged into master on 2026-10-28. This is milestones M0 to M2 of the
Mermaid plan; the rest of Phase 3 is not started.

- Flowcharts without subgraphs are drawn as text. When the normal drawing
  is too wide, folio tries narrower forms (compact, shorter label lines,
  turned top-down) before it shows an outline. Every drawing is checked
  first: its lines must join exactly the nodes the source links.
- An outline shown because nothing fits says why in its bottom rule: "12
  columns too wide", or "no drawing passed the checks". When only the
  text width is in the way, the footer offers `w full width`, which draws
  it (see "Text width" below).
- Flowcharts with subgraphs get an outline of their groups and edges, and
  sequence diagrams get a numbered transcript. Other diagram types,
  unsupported syntax and unclosed fences show their source with a reason
  ("Not drawn: …").
- On a focused diagram, `s` switches between drawing and source, `c`
  copies what is shown, and `y` copies the Mermaid source.
- `src/diagram/` (about 9,300 lines with its unit tests) is a port of the
  Python prototype. It was compared with the prototype line by line on
  about 24,000 real diagrams, then went through two rounds of review and
  fixes. Some fixes change drawings on purpose, so these now differ from
  the prototype.
- 236 tests (156 in `src/diagram`). New ones cover the parsers, every
  ladder step, the checks, random graphs that must never panic, outlines
  at every width from 1 to 120, and focus kept across a relayout and a
  reload. A `diagrams` fixture adds snapshots and joins the width check.

Gate, on a held-out sample of 6,496 real Mermaid blocks that played no part
in building the prototype (release build):

| Check | Needs | Result |
|---|---|---|
| Flowcharts that parse | ≥ 95% | 95.4% |
| Drawn at 78 columns, no subgraphs | ≥ 88% | 94.9% |
| Drawn at 78 columns, all parsed flowcharts | ≥ 75% | 82.0% |
| Fitting drawings that fail a check | < 0.5% | 0.1% (11 of 18,504) |
| Crashes | 0 | 0 |
| Same output when drawn twice | yes | yes |
| Time for all steps of one diagram, p99 | ≤ 20 ms | 6.0 ms (max 23.5 ms) |
| Over the work limit or the size caps | ≤ 0.2% | 0.1% (5 diagrams) |

98.6% of sequence diagrams parse. A diagram that reaches the work limit
(500,000 steps, roughly 17 to 33 ms) before a drawing fits gets its
outline. The last gate, a readability review of 50 diagrams against other
tools, needs a person and is still to do.

Known gaps and next steps:

- M3: an ASCII charset, BT and RL diagrams drawn in their own direction
  (now drawn top-down or left to right, with a note), a budget for
  documents with many diagrams, and segment splitting in the router.
- M3b: subgraph frames. M4: drawn sequence diagrams.
- M5: a full-screen viewer. Until then `Enter` copies the source, and a
  diagram too wide for the screen shows only its outline, with a note
  saying how many more columns it needs.
- Not done yet: style snapshots, a light-background terminal check and a
  glyph check on Mac terminals.

Details are in [docs/mermaid-plan.md](docs/mermaid-plan.md), under
"Implementation status".

## Text width (2026-12-07)

The text was capped at 100 columns, so on a wide monitor it sat in a narrow
strip in the middle, and wide tables wrapped every cell. Now the reader
sets the width:

- `+` and `-` make the text 10 columns wider or narrower, starting from the
  width shown. A count multiplies the step (`3+` is 30 columns). Widening
  to the window's edge or past it switches to the whole window. 10 columns
  is the narrowest.
- `w` switches between the whole window and the width set before. Each of
  these keys shows the new width in the footer.
- The width is saved in the state file as soon as it changes, as
  `"width": {"columns": 140}`. While the text fills the window, `"full":
  true` is added, and the 140 is kept so that `w` can go back to it in a
  later run. folio uses the saved width the next time it runs in a
  terminal. `--width N` or `--width full` sets the width for one run and
  saves nothing; a key pressed during that run does save. A width folio
  can't read is ignored, and the rest of the file still loads.
- Output that doesn't go to a terminal (a pipe or a file) still defaults to
  80 columns and ignores the saved width. In a terminal, `--paging never`
  and a short document printed instead of paged use the saved width, like
  the pager.
- When a diagram is shown as an outline but would be drawn at the window's
  full width, its footer offers `w full width` as the first key. This
  replaces the old `needs --width W` hint, which meant restarting folio.

Tested with unit tests for the keys, messages, saving and `--width`
parsing, and in a 200-column tmux window: `w` fills columns 2 to 199, the
width survives a restart, and `--width 80` leaves the saved width alone.
The help screen still fits in 24 rows.

## Testing

- Snapshot tests of layout output at widths 40, 80 and 120 (`tests/`).
- Invariant tests: no rendered line is wider than the layout width, at every
  width from 20 to 140, for every fixture.
- Unit tests for wrapping, table column widths and search mapping.
- Manual terminal check list: iTerm2, Terminal.app, Ghostty, kitty, WezTerm,
  Alacritty, GNOME Terminal, Konsole, plus tmux and SSH.

Development happens on Windows with WSL Ubuntu. The pager is tested in WSL
through tmux (`send-keys` and `capture-pane`). A final visual check needs a
real Mac.
