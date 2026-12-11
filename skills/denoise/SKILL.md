---
name: denoise
description: Strip noisy AI writing patterns, commentary and filler from text while keeping every fact. Use when the user invokes "/denoise", or asks to denoise, de-fluff or cut the filler from a message, pasted text or file.
---

# Denoise

Cut text down to its information. Remove AI writing patterns, commentary and filler. Keep every fact, number, name, decision, caveat, limitation and action.

## Input

`/denoise [target]`

- No target: the previous assistant message.
- Quoted or pasted text: that text.
- A file path: that file. Write the result back to the file.

## Method

Delete first. Most noise is a whole sentence or clause that can go without replacement. Rewrite only when deleting would lose information or break grammar, and then use the fewest words that keep the meaning.

Do not add facts, caveats, advice, structure or new work. Do not change technical terms, code, commands, paths, quotes or numbers. Keep the original's formatting (headings, lists, tables, code blocks) unless a structure exists only to carry noise, such as a one-item list or a heading over a single line.

## Rules

Read `references/denoise.md` for what to remove and what to keep.

## Output

- Previous message or pasted text: return only the denoised text. No preamble, no list of changes.
- File: write the file, then give one line on what was cut.

If nothing can be cut without losing information, return the text unchanged and say so in one line.
