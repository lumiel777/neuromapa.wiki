# Neuromapa with GPT (Codex)

*[Versión en español](GPT-y-Codex)*

Neuromapa was born for Claude Code, but your memory is also useful to **Codex**, OpenAI's coding agent, which runs
on GPT models. With two pieces, Codex works with the same notes as Claude:

- **The connector:** Codex can look up your notes when it needs to (`sobre`, `buscar`, `leer_nota`), read-only.
- **The hint:** with a hook, every request gets the right note automatically, just like Claude with automatic
  context.

It was tested with the Codex desktop app on Windows. Codex in the terminal uses the same `~/.codex` folder, but it
hasn't been tested there.

## Before you start

1. **Neuromapa installed in Claude Code**, and Claude Code opened at least once after installing: that records where
   your data lives, and the copy in step 2 finds it on its own.
2. **A copy of Neuromapa in a folder that doesn't move.** The plugin's folder changes with every version, so Codex
   needs its own:

   ```
   git clone https://github.com/lumiel777/neuromapa.git ~/neuromapa
   ```

   On Windows, for example, `C:\neuromapa`. When you update Neuromapa, run `git pull` in that folder. It uses your
   same configuration and notes: nothing else to set up.
3. **Python 3.10 or newer** (the same one the plugin uses).

## Step 1: the connector

Add this at the end of `~/.codex/config.toml` (on Windows, `%USERPROFILE%\.codex\config.toml`):

```toml
[mcp_servers.neuromapa]
command = "python3"
args = ["/home/<your user>/neuromapa/conector_mcp.py"]
```

On Windows:

```toml
[mcp_servers.neuromapa]
command = "py"
args = ["-3", 'C:\neuromapa\conector_mcp.py']
```

(The path goes in single quotes so TOML doesn't read the backslashes.) If your data lives in another folder, add
`env = { CEREBRO_CONFIG = "<path to your config.json>" }`.

Restart Codex and try it: «use the neuromapa sobre tool: what do we know about *a topic from your notes*?». Codex
calls `sobre`, reads the notes that help and answers with them. In the map, that chat shows up as «Chat de Codex».

## Step 2: the hint on every request

Create `~/.codex/hooks.json` (on Windows, `%USERPROFILE%\.codex\hooks.json`):

```json
{"hooks": {"UserPromptSubmit": [{"hooks": [{"type": "command",
  "command": "python3 /home/<your user>/neuromapa/hook_servir.py --codex",
  "timeout": 30, "statusMessage": "Neuromapa is searching the memory"}]}]}}
```

On Windows, `"command": "py -3 C:\\neuromapa\\hook_servir.py --codex"`. If you already have hooks in `config.toml`
(a `[hooks]` section), add it there instead of creating the file: Codex warns if there are hooks in both places.

The first time, **Codex asks you to approve the hook**: accept it. To test it, open a new chat and, **in the same
message**, ask about a topic from your notes and whether it got a text from Neuromapa. It has to be the same
message: in a later one, Codex has already summarized the chat and doesn't have it at hand.

**Mind the folder:** if your `config.json` lists projects, the hint only arrives when you open Codex in one of their
folders (as in Claude Code). If it doesn't list any, it arrives in any folder.

## Getting the most out of it

- **Open Codex in the project's folder.** That way the hint knows which project you mean and gives you its notes.
- **Ask with the words your notes use.** The hint searches by words: the more specific the request, the better the
  note it brings.
- **If it didn't use it, ask for it:** «search Neuromapa for what we decided about…».
- **It doesn't repeat itself.** In the same chat, a note it already gave comes without the quote, and if everything
  it found was already given, it adds nothing (it remembers for 3 hours). So no tokens are wasted.
- **Codex reads, it doesn't write.** The connector is read-only: the memory is written by Claude Code (or you). If
  Codex solved something worth remembering, add it to the memory so both know it.
- **Check that everything is in place:** `neuromapa chequeo` (from Claude Code) says «Codex: el conector y la pista
  están puestos» (the connector and the hint are set up), or which one is missing.

## What reaches OpenAI

Neuromapa sends nothing on its own. But whatever Codex reads (the notes it opens through the connector and the hint
on every request, if you added the hook) goes to OpenAI, like any file Codex opens. Anything shaped like a key
(`sk-…`, `ghp_…`, a private key, a long mix of letters and numbers) is masked as `[tapado]`.

On your computer, Neuromapa records only which tool Codex used and which notes it returned, never what you asked;
and, to avoid repeating the hint, which note and lines it gave in each chat, never the request.

## Not yet

- **The live map doesn't show what Codex does inside:** only its lookups in Neuromapa, as «Chat de Codex».
- **What Neuromapa learns from your use doesn't count Codex's hints** (it can't see which notes Codex reads next).
- If Codex summarizes the chat, it may lose a hint it had already received.

## What about ChatGPT?

It hasn't been tested with the ChatGPT app or website. What works with any AI is copy and paste: from your copy of
Neuromapa, in a terminal,

```
sh ~/neuromapa/bin/neuromapa --sobre "the topic"
```

(on Windows, `C:\neuromapa\bin\neuromapa.cmd --sobre "the topic"`) lists which notes to read, the recorded decisions
and the facts that went stale. Paste it into the chat along with your question. Whatever you paste goes to OpenAI.

## If something doesn't work

| What happens | What to check |
|---|---|
| Codex doesn't show Neuromapa's tools | The path in `config.toml` (on Windows, in single quotes), that `python3` or `py` exists, and restart Codex |
| The hint doesn't arrive | That you approved the hook, that Codex is open in the folder of a project from your `config.json`, and that the request touches a topic from your notes |
| It finds the wrong notes | Try the same request with `/neuromapa:sobre` in Claude Code: if it brings the same there, the note needs better words (a clearer `description` or `aliases`) |
| Anything else | Open an [issue](https://github.com/lumiel777/neuromapa/issues) |

Technical details (in Spanish):
[How it works, «Codex (opcional)»](https://github.com/lumiel777/neuromapa/blob/main/docs/como-funciona.md#codex-opcional).
