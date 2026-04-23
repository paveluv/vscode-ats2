# vscode-ats2

Syntax highlighting for [ATS2](https://www.cs.bu.edu/~hwxi/ATS/ATS2.html)
inside Cursor / VS Code. Activates on files ending in `.dats`, `.sats`,
and `.hats`.

## What it highlights

- Block comments `(* … *)` (nested) and `//` line comments, plus the
  `////` rest-of-file comment.
- String literals (`"…"`) and character literals (`'x'`, with ATS2
  escapes including `'\('`).
- Decimal, hex, and floating-point numbers.
- Declaration keywords (`fun`, `fn`, `val`, `var`, `implement`,
  `datatype`, `typedef`, `vtypedef`, `staload`, `dynload`, `assume`,
  `abstype`, `exception`, `extern`, …).
- Control-flow keywords (`if`, `then`, `else`, `case+`, `case-`,
  `begin`, `end`, `while`, `for`, `try`, `with`, `when`, `where`, …).
- Type-level keywords (`type`, `vtype`, `t0ype`, `viewtype`, `prop`,
  `view`, …) and a few common prelude type names (`int`, `bool`,
  `string`, `List0`, `Option`, `ptr`, `ref`, …).
- Special `$…` forms (`$raise`, `$UN`, `$list`, `$tup`, `$extern`,
  `$effmask_*`, …) and `#…` preprocessor directives (`#define`,
  `#include`, `#staload`, `#ifdef`, …).
- Embedded C blocks `%{ … %}` (including the `%{^`, `%{$`, `%{#`
  variants), handed off to the C grammar if available.
- Effect/closure annotations (`-<cloref1>`, `-<fun>`, …).
- Termination metrics `.<…>.` on recursive functions.
- Uppercase-initial identifiers shown as types; lowercase identifiers
  allow a trailing `?`, `!`, or `'` (so `null?`, `set!`, `x'` all
  tokenize cleanly).

## Install

From this directory, either:

```bash
# 1. Copy the whole extension into the user-extensions directory:
cp -r ../vscode-ats2 ~/.cursor/extensions/local.vscode-ats2-0.1.0
# (or ~/.vscode/extensions/ for plain VS Code)

# 2. Or symlink it so further edits show up on reload:
ln -s "$(pwd)" ~/.cursor/extensions/local.vscode-ats2-0.1.0
```

Then reload the editor (`Developer: Reload Window`). Open any
`*.dats` / `*.sats` / `*.hats` file to see highlighting.

## Uninstall

```bash
rm -rf ~/.cursor/extensions/local.vscode-ats2-0.1.0
```
