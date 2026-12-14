# WhiskyBoss OS — 第 1001 個網站

**Live: https://whiskyboss.github.io/whiskyboss-os/**

A complete operating system that runs in your browser — site #1001 in the
WhiskyBoss collection, and a 10,000-line challenge that ended at
**33,093 lines** of hand-written code (HTML + CSS + JS, zero dependencies,
no build step).

## What's inside

- **OS core** — boot splash, window manager (drag/resize/snap/maximize/
  Alt-Tab), desktop icons, taskbar, start menu, notifications, settings,
  and a persistent virtual filesystem (localStorage) shared by every app.
- **Terminal** — 60 commands with pipes, redirects, variables, tab
  completion. Try `neofetch`, `kv run ~/Programs/fib.kv`, `ls ~/Programs | wc -l`.
- **WhiskyBoss Lang** — a programming language built from scratch: lexer,
  parser, bytecode compiler, stack VM with mark-sweep GC, standard library,
  IDE with syntax highlighting + autocomplete, and a debugger with
  breakpoints/stepping/locals/heap stats. Programs can read/write the VFS.
- **WhiskyBoss Sheet** — spreadsheet with formula engine, dependency-graph
  recalc, cycle detection, 149 functions, formatting, conditional
  formatting, charts, CSV import/export, undo/redo.
- **WhiskyBoss City** — city simulator: zoning, roads/traffic, power & water
  grids, services coverage, RCI demand, monthly budget, loans, disasters,
  overlays, graphs. Exports its budget as a `.sheet` file.
- **Small apps** — file manager, text editor, paint, calculator, chiptune
  music player, minesweeper, system monitor, settings, about.

Everything interoperates through the shared filesystem: write a `.kv`
program in the IDE, run it from the terminal; export a city budget and open
it in the spreadsheet. Files survive reloads.

## Structure

```
index.html      entry point
css/os.css      all styling
js/kernel.js    boot, app registry, event bus, storage
js/vfs.js       virtual filesystem + seed tree
js/wm.js        window manager
js/desktop.js   desktop, taskbar, start menu, notifications
js/ui.js        shared widgets + canvas charts
js/shell.js     terminal + command interpreter
js/apps-*.js    file manager + small apps
js/lang-*.js    lexer / parser / compiler / VM / stdlib / IDE
js/sheet-*.js   engine / 149 functions / charts / UI
js/city-*.js    simulation / renderer / UI
tests/          Node test suites (1,104 assertions)
```

## Tests

```sh
for t in tests/test-*.js; do node "$t"; done
```

## Disclaimer

Non-profit, educational use only. Simulated models (city, system monitor,
etc.) are illustrative （示意） and do not represent real data or professional
advice. Spreadsheet examples are not investment advice.
未滿十八歲禁止飲酒。

## Copyright

Copyright © WhiskyBoss. All rights reserved. No copying, modification,
or redistribution without permission; licensing inquiries via GitHub issue.
