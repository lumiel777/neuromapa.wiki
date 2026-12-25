# Neuromapa (English summary)

**Claude Code's memory as a live 3D brain.** Neuromapa gathers the notes Claude Code keeps about your projects
(`~/.claude/projects/*/memory/`, your `CLAUDE.md` files and any documents you choose) and draws them as a brain: each
note is a shape, and each time a note mentions another one, a connection. While Claude works, you see what it reads
and edits, in which chat, and which agents it launched.

It also:

- **checks your notes** (`/neuromapa:salud`): links to notes that no longer exist, repeated memories, and, if you add
  your projects, `file:line` references that moved and commits that don't exist;
- **finds what you already know** (`/neuromapa:sobre topic`): which notes to read first, outdated facts, recorded
  decisions and the code those notes cite, so Claude checks it before answering;
- **learns from your use**: files and notes used together get connected, and what isn't used fades away;
- **helps keep the memory tidy**: it can split a note that got too long, list what your notes say is still pending, and
  tell you what a note said before and when it changed. It shows the plan first and writes only with your OK.

Everything runs on your computer. There is no telemetry and no server of its own.

## Install

You need [Claude Code](https://code.claude.com), [Python](https://www.python.org/downloads/) 3.10 or newer and
[git](https://git-scm.com/downloads). Then:

```
claude plugin marketplace add lumiel777/neuromapa
claude plugin install neuromapa@neuromapa
```

Close and reopen Claude Code, then try `/neuromapa:abrir` (the map), `/neuromapa:salud` (the check-up) and
`/neuromapa:sobre <topic>` (the search). `/neuromapa:abrir --demo` shows the map with made-up notes.

## Update

```
claude plugin marketplace update neuromapa
claude plugin update neuromapa@neuromapa
```

Then close and reopen Claude Code: the new version only takes effect then. If the map was running, open it with
`/neuromapa:abrir --reiniciar`, because the one still running has the old version. Your configuration and what it
learned stay as they were. `claude plugin list` shows the installed version next to neuromapa, and the
[CHANGELOG](https://github.com/lumiel777/neuromapa/blob/main/CHANGELOG.md) says what each version changed.

## Guides in English

- **[Neuromapa and Obsidian](Obsidian-English)**: open Claude's memory in Obsidian, or add your vault so Claude
  uses it.
- **[Neuromapa with GPT (Codex)](GPT-and-Codex-English)**: have Codex work with the same notes as Claude.

## More

- The full [README in English](https://github.com/lumiel777/neuromapa/blob/main/README.md), plus [how it works](https://github.com/lumiel777/neuromapa/blob/main/docs/how-it-works.md) and [how to test it](https://github.com/lumiel777/neuromapa/blob/main/docs/testing.md).
- The rest of this wiki is in Spanish: [Inicio](Home).
- Problems: [open an issue](https://github.com/lumiel777/neuromapa/issues). Security problems go through
  [SECURITY.md](https://github.com/lumiel777/neuromapa/blob/main/SECURITY.md), not a public issue.

Neuromapa is in testing (version 0.1) and is open source under the MIT license.
