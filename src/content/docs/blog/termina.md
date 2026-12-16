---
title: "Termina: a lightweight Warp-style terminal, written in my own language"
date: 2026-12-16
tags:
  - termina
  - lyra
  - terminals
excerpt: I only wanted two things from Warp — blocks and a real editor for the command line — so I built a terminal that does just those, in Lyra.
---

There are two things I really like about [Warp](https://www.warp.dev): the command line is a
real text editor instead of a shell's line editor, and each command and its output becomes a
_block_ you can act on. I don't need the AI, the accounts, or most of the other features. So I
built my own lightweight terminal that does just those two things: **Termina**. It runs on
macOS and Linux and it's MIT licensed. [GitHub Repo](https://github.com/Lyra-Language/termina)

Oh, and it's written in my own programming language, [Lyra](https://github.com/Lyra-Language/lyra).

![Commands as blocks, a failed one marked in red, the command line boxed at the bottom](../../../assets/blog/termina/blocks.png)

## The command line is an editor

With zsh or bash (4.4+), the prompt's input is replaced by an editor of Termina's own, pinned
to the bottom of the window. It does what you'd expect from a text box and not from readline:

- several lines, with the mouse: click to place the caret, drag or double-click to select
- undo, the system clipboard, history
- motions and deletes by _character as you see it_, so an accented letter, a flag, or an
  emoji with a skin tone is one keypress, not four
- syntax colors, with a command the shell can't find shown in red before you run it
- Tab completion is **the shell's own**, shown in a menu, so your existing completions work

![Tab completion in a menu above the command line, with syntax colors](../../../assets/blog/termina/completion.png)

When you press Return, the text goes to the shell as a bracketed paste. The shell still runs
everything; Termina just owns the editing.

## Blocks

Each command and its output is drawn as a card, showing how long it ran and, if it failed,
its exit status with a red bar down the side. For now there are only a few actions:

- **copy**: right-click the command or the output to copy that part, or use the copy button
- **fold**: collapse a finished block's output to a line count, and expand it again
- **select** the whole block

## How it works

Blocks come from standard shell-integration marks, not from guessing at prompts. Termina
starts zsh (through `ZDOTDIR`) or bash (through `--rcfile`) with a small integration script
that still loads your normal config. The script emits OSC 133 marks (prompt start, command
start, output start, end with exit status) and OSC 7 for the working directory. Termina
reads those marks out of the byte stream to split the screen into blocks, and to tell when
the shell is at a prompt so it can hand input to the editor.

Anything without the marks, like an older bash, another shell, or a remote shell over ssh,
just gets a normal terminal. Underneath, Termina is a full VT emulator: 16, 256, and 24-bit
color, wide characters, the alternate screen, and mouse reporting. vim, less, and top all
work. The parser follows Paul Williams' DEC state machine.

## Why Lyra?

Lyra is a compiled language I've been building, mainly aimed at games (it compiles through
LLVM). Termina is about 13,000 lines of it, and it's drawn with Lyra's own GUI framework,
`ui`, on top of SDL3, with HarfBuzz and FreeType for text.

Writing a real application in my own language is the best test it gets, and Termina has
been a good one. It crashed on every keystroke until I found that a `match` arm overwriting
the value it matched freed memory its bindings were still reading. That was a compiler bug
in Lyra's ownership pass, not a Termina bug. It also crashed at start-up because two types
named `Theme` in different modules shared generated retain code, and it caught the
typechecker letting a `[]bool` into a `[]Item` field. Each one was fixed in the compiler,
which is the point: Termina keeps Lyra honest.

## Status

It's early, but I use it every day. Tabs, settings (font, colors, a
see-through background blurred on macOS) and restoring open tabs all work.

![Three tabs open, each in its own directory](../../../assets/blog/termina/tabs.png)

![The Settings tab: font, size, spacing, theme and every color](../../../assets/blog/termina/settings.png)

There's no Windows support yet, because Lyra's standard library is POSIX-only for now.
Releases are a signed, notarized Mac app (Apple silicon) and Linux AppImages for x86_64 and
arm64.

I'd love feedback, especially on which block actions you'd want.
