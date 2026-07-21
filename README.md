# /jp — Japanese → English lookup

A Claude Code slash command for quick Japanese lookups: reading, natural
translation, kanji breakdown, example sentences, and a short usage note.

This repo is fully self-contained — `jp.md` has no external file or script
dependencies. The only optional extra is **chain-mode** (see below), which
uses Claude Code's own built-in global instructions file, not any custom
tooling.

## Requirements
- [Claude Code](https://docs.claude.com/claude-code) installed and working
  (i.e. `~/.claude/` exists on your machine).
- Nothing else. No scripts, no runtime, no OS-specific tooling.

## Install

1. Clone this repo wherever you like on your machine, e.g.:
   ```bash
   git clone <your-repo-url> ~/dev/jp
   ```

2. Register it as a Claude Code command by symlinking it into
   `~/.claude/commands/`:
   ```bash
   mkdir -p ~/.claude/commands
   ln -s ~/dev/jp/jp.md ~/.claude/commands/jp.md
   ```
   A symlink means future `git pull`s in this repo update the live command
   automatically. If you'd rather not symlink, copying `jp.md` into
   `~/.claude/commands/jp.md` also works — you'll just need to re-copy it
   after every update.

3. Restart Claude Code (or start a new session) and confirm it's picked up:
   ```
   /jp 猫
   ```
   If that returns a reading/translation/kanji breakdown, you're done —
   skip to Usage. Continue below only if you also want chain-mode.

## Enabling chain-mode (optional)

By default `/jp` only runs when you explicitly type `/jp <text>`.
Chain-mode adds one convenience: after using `/jp` once, you can send a
**bare Japanese word on its own**, with no `/jp` prefix, and get another
lookup automatically. Sending English or a full sentence/question breaks
the chain and gets an ordinary response instead.

This can't be written inside `jp.md` itself — Claude Code only loads a
command's full body on the turn you actually type `/jp`. A later turn
where you just send a bare word, with no `/jp`, never re-reads `jp.md` at
all, so there's nothing there to catch it. Chain-mode has to live in an
instruction that's present in *every* turn's context regardless of what
command was last run. Claude Code already has a built-in mechanism for
exactly that: the global `~/.claude/CLAUDE.md` file, loaded automatically
into every session with no extra hook, script, or dependency required.

To enable it, open (or create) `~/.claude/CLAUDE.md` and append:

```markdown
## /jp chain mode
After I invoke `/jp`, if my very next message is a bare Japanese word or
short phrase — no English, no full question, no other surrounding
context — treat it as an implicit `/jp` lookup on that text, using the
exact same response format `/jp` defines, without requiring me to type
`/jp` again.

If my next message is English, a full sentence/question, or otherwise
clearly not a lookup request, respond normally instead — do not force it
into a lookup.
```

That's the entire setup — no `jq`, no SessionStart hook, no additional
files. Skipping this step doesn't break anything; `/jp` on its own still
works exactly as documented below, you just won't get the auto-chaining
shortcut.

## Usage

```
/jp <japanese word, phrase, or sentence>
```

Returns, in order:

1. **Reading** — kana + romaji, tagged `[formal]` / `[daily]` / `[general]`
2. **Translation** — natural English (plus literal, if it meaningfully differs)
3. **Kanji** — one-line gloss per kanji character (skipped for kana-only
   input or full sentences)
4. **Breakdown** — a particle/word table for a sentence, or 1–2 related
   words/collocations for a single word
5. **Example sentences** — three natural sentences (Japanese / romaji / English)
6. **Note** — a short note written in Japanese (no furigana) on nuance,
   register, or common mistakes

Example:
```
/jp 退職届
```

With chain-mode enabled, after that you can just type another word, e.g.:
```
辞表
```
and get a fresh lookup without retyping `/jp`.

## Random level word (`/jp n1` / `n2` / `n3`)

Instead of a word to look up, pass a bare JLPT level:

```
/jp n2
```

This picks one Japanese word commonly placed at that level and runs the
normal lookup on it, with a `🎲 Random N2 word` marker above the Reading
line so you know it was auto-picked rather than typed by you.

Note: JLPT hasn't published an official per-level vocabulary list since
2010, so any "N1/N2/N3" tag — here or on any study site — is a
community-derived approximation. That's not a staleness problem
(vocabulary doesn't meaningfully shift year to year), but different
publishers do draw the N2/N1 boundary in slightly different places for
advanced/literary words, so an occasional pick may be filed a level off
from where another source would put it.
