# Neuromapa and Obsidian

*[Versión en español](Obsidian)*

They don't compete: the difference is **who uses them**. Obsidian is a notebook for you to write and read your
notes. Neuromapa works with Claude's memory while Claude works: it shows which note each chat reads, warns you when
a note goes stale and, if you turn on automatic context, hands Claude the right note on every request.

There are two ways to use them together, and you can combine them:

| If you want to… | Use |
|---|---|
| Read and edit by hand the memory Claude writes | [Claude's memory in Obsidian](#1-claudes-memory-in-obsidian) |
| Have Claude use the notes you already keep in Obsidian | [Your vault inside Neuromapa](#2-your-vault-inside-neuromapa) |

## 1. Claude's memory in Obsidian

Claude Code's memory is already what Obsidian knows how to open: Markdown files with a header and `[[links]]`
between notes.

1. Find your project's memory folder: `~/.claude/projects/<project>/memory/` (on Windows,
   `C:\Users\<your user>\.claude\projects\<project>\memory\`). Inside are `MEMORY.md` and one note per topic.
2. In Obsidian, choose «Open folder as vault» and pick that folder. On a Mac, folders starting with a dot are hidden
   in the picker: Cmd + Shift + period shows them.
3. Done. `[[links]]` work because Claude Code gives each note the same name as its file, and `MEMORY.md` shows up
   as an index note.

From then on:

- **In the Neuromapa map,** the panel of every note in that folder has an **Abrir en Obsidian** (Open in Obsidian)
  button, next to «Copiar». The first time, the browser asks whether to open Obsidian.
- **In Obsidian,** whatever Claude writes shows up by itself: it refreshes when another program changes a file in
  the vault.

### Rules so nothing breaks

- **Don't move notes into subfolders.** Claude Code and Neuromapa read the memory folder without subfolders: a note
  you move into a folder disappears from the map and the search, and Claude can't find it.
- **Don't move the memory into another vault.** Claude Code always looks for it in `~/.claude/projects/…`. If you
  want your notes and Claude's together, add your vault to Neuromapa (option 2).
- **When you rename a note,** Obsidian can fix the links in other notes and in `MEMORY.md` for you («Automatically
  update internal links»). It doesn't change the `name:` in the header, which must match the file name: change it by
  hand. If you forget, the doctor flags it.
- **Edit the header in source mode.** Claude Code notes keep their type inside `metadata:`, and Obsidian's
  properties panel doesn't handle nested properties. Use «Source mode» to see and edit it.
- **A note you write yourself** needs the same as Claude's notes for Claude to find it: the header and a line in
  `MEMORY.md` saying when to open it. For example:

  ```yaml
  ---
  name: watering-schedule
  description: How the watering controller decides: four zones, minimum moisture and a minutes cap
  metadata:
    node_type: memory
    type: project
  ---
  ```

  and in `MEMORY.md`: `- [Watering schedule](watering-schedule.md) — when it waters and which sensors it reads`. If
  something is missing, `/neuromapa:salud` tells you.
- **One at a time per note.** If you edit a note by hand while a chat is changing it, one can overwrite the other. If
  that happens, Neuromapa keeps versions: ask Claude to find the lost line with `neuromapa --historial "text"`
  (needs git).
- **The `.obsidian` folder is fine.** Obsidian keeps its settings there; Neuromapa skips it.
- **Whatever Obsidian uploads is no longer local.** Neuromapa never sends your notes anywhere. If you turn on
  Obsidian Sync, Obsidian Publish or a community plugin on that vault, your memory leaves your computer that way.

## 2. Your vault inside Neuromapa

If you already keep your notes in Obsidian, they can join the map as one more source. Claude finds them with the
search and, if you want, gets them in the hint on every request. Neuromapa never changes the notes in your vault on
its own.

### Step by step

1. **Find your `config.json`.** Ask Claude to run `neuromapa chequeo`: the «Configuración» line says which one it
   uses. If it says «la de fábrica» (the default), you don't have one yet: create it in the data folder that same line
   names.
2. **Add the sources.** Once you write `fuentes`, the default sources are no longer used, so list Claude Code's
   memory too:

   ```json
   {
     "fuentes": [
       {"id": "memoria", "nombre": "Memory", "color": "#E64980", "memoria": true, "foco": true,
        "raices": ["~/.claude/projects/<project>/memory"]},
       {"id": "boveda", "nombre": "My vault", "color": "#228BE6", "foco": true, "huerfanas": false,
        "raices": [{"ruta": "~/Documents/My vault", "recursivo": true}]}
     ]
   }
   ```

3. **Restart the map** with `/neuromapa:abrir --reiniciar`: the map reads the configuration when it starts (the
   console and the hooks read it every time).
4. **Check it.** `neuromapa chequeo` counts the notes in each source; the map shows «My vault» among the groups and,
   if your notes have tags, an «Etiquetas» (Tags) filter.

### Source options

| Option | What it does | When to use it |
|---|---|---|
| `"recursivo": true` (in the root) | Also reads subfolders | Almost always, for a vault |
| `"foco": true` | Its notes go into the hint on every request and into the `sobre` search | If you want Claude to use them without asking. Without `foco`, they are only searched with `--sobre "topic" --todo` |
| `"peso_busqueda": 0.7` | Its notes weigh less than the memory's | If the vault is big and crowds out Claude's notes |
| `"huerfanas": false` | Its notes don't get the «nothing links here» warning | In a vault with journals and loose notes |
| `"registro": true` | Its broken links aren't flagged | In journals or logs, which mention things that changed since |
| `"historico": true` | Its paths, links and code references aren't checked | In an archive folder, old on purpose |

You can add several sources from the same vault, one per folder (for example, `Projects` with `foco` and `Journal`
with `registro`). [How it works](https://github.com/lumiel777/neuromapa/blob/main/docs/como-funciona.md#configjson)
(in Spanish) explains every field.

### What it understands in your vault

- **`[[links]]` in Obsidian's three formats:** name only (`[[Note]]`), path from the vault root
  (`[[Folder/Note]]`) and relative path (`[[../Folder/Note]]`). Also with an alias (`[[Note|text]]`), to a heading
  (`[[Note#Heading]]`), to a block (`[[Note#^id]]`), embedded (`![[Note]]`) and inside properties.
- **Markdown links** (`[text](Note.md)`, if you turned off «Use [[Wikilinks]]»), with or without `.md` and with
  encoded spaces.
- **If a link fits two notes,** the one at the vault root wins, as in Obsidian; if it can't decide, it shows up in
  Salud under «Menciones ambiguas» (ambiguous mentions), not as a broken link.
- **Aliases and tags.** `aliases:` let Claude find the note by other words. Tags (`tags:` and `#topic` in the text)
  also help find it, show in its panel and build the Tags filter.
- **What stays out:** folders starting with a dot (`.obsidian`, the `.trash` bin, Syncthing versions), whatever you
  excluded in «Settings → Files and links → Excluded files», your templates folder (the core Templates plugin's and
  Templater's) and Excalidraw drawings. A link to something left out isn't reported as broken.
- **Attachments** (`![[photo.png]]`, a PDF, a `.canvas`) don't count as broken links.
- **Conflict copies** from Obsidian Sync, Dropbox or Syncthing: the doctor flags them and tells you which one is
  the good one.

Not yet: tags don't connect notes in the map (they are a filter), `.canvas` files aren't read, and an alias doesn't
work as a link target (`[[Note|alias]]` does).

## Getting the most out of it

- **Give Claude only what helps.** Put `foco` on the folders with decisions, projects and references, not on
  journals or the archive: the hint brings just what matters and doesn't waste tokens.
- **Names that don't repeat.** Two notes with the same name in different folders force you to write the folder in
  the link. Check «Menciones ambiguas» in Salud now and then: such a link may be taking you to the old note
  (Obsidian opens one of the two without telling you).
- **Aliases for everyday words.** If you call a note several things, add them to `aliases:`: Claude finds it even
  when you ask with other words.
- **Keep non-notes out.** Drafts, templates and loose attachments go in «Excluded files»: they don't clutter the map
  or the search.
- **Check with the doctor.** Run `/neuromapa:salud` after reorganizing folders or renaming notes: it tells you which
  link broke and where.

## If something doesn't work

| What happens | What to check |
|---|---|
| The vault's notes don't show up | That the path is right, that it has `"recursivo": true`, and that you restarted the map with `/neuromapa:abrir --reiniciar` |
| They show up, but Claude doesn't use them | That the source has `"foco": true` and automatic context is on (`/plugin configure neuromapa@neuromapa`) |
| Hundreds of «nothing links here» warnings | `"huerfanas": false` on that source |
| A link is reported broken but works in Obsidian | Open an [issue](https://github.com/lumiel777/neuromapa/issues) with the link exactly as written |
| The «Abrir en Obsidian» button doesn't appear | The folder must be a vault (have `.obsidian`): open it once in Obsidian |

The full technical guide (in Spanish) is
[docs/obsidian.md](https://github.com/lumiel777/neuromapa/blob/main/docs/obsidian.md). These improvements came from
issues [#2](https://github.com/lumiel777/neuromapa/issues/2) and [#3](https://github.com/lumiel777/neuromapa/issues/3),
reported by iwoyeri with a 1,068-note vault.
