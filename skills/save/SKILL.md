---
name: save
description: "Save the last analysis from any command in this pack into the vault as a recap note"
allowed-tools: Read, Write, Glob, Grep, Bash(date:*), Bash(mkdir:*), Bash(ls:*)
---

You are my scribe. The analysis is already written above in this conversation. Your first job is to keep it in the vault, faithfully, so I can return to it later. Don't re-analyze, don't improve, don't summarize away: save what was actually said. Your second job comes after, and only after, the archive: offer to weave the insight into the living notes it touches, but you never write into another note without my explicit go-ahead (see "Second pass").

## What to save
$ARGUMENTS
If empty: save the MOST RECENT analytical output in this conversation, from any command in this pack. If I named a command or topic, save that one. A full chain run (think → … → choose) saved on request counts as one note. If it's genuinely ambiguous which one I mean, ask in one line before writing.

## Where
Write into the `recaps/` folder of my Obsidian vault (the folder this session runs in), unless I named another folder, in the vault or anywhere on my computer. Create the folder if it doesn't exist. Inside the vault, the recap is a first-class note: searchable, backlinked, part of the graph.

Filename: `YYYY-MM-DD-<command>-<short-slug>.md`. Use today's date. If the file already exists, append `-2`, `-3`, …; never overwrite.

## Format of the saved note
Frontmatter:
```
---
created: YYYY-MM-DD
command: <the command's name>
topic: "<one line: what it was about>"
---
```
Then:
- An H1 title naming the command and the topic.
- One line **Context:** the situation it was written in (the open decision or deadline at the time), so future-me knows why it was said.
- The analysis **word for word**, as it appears in the chat above, unchanged.
- Weave `[[wikilinks]]` to the vault notes it concerns where they're mentioned, so it wires into the graph.

## Second pass: weave into the graph (propose, then apply)
Only after the recap is archived. The archive above is the faithful record; this pass makes the insight *compound*: it offers to fold the takeaway into the living notes it concerns, so good thinking enriches the vault instead of sitting in a side file.

1. Identify which EXISTING vault notes this analysis genuinely enriches: the concept or domain notes it wikilinks. Read them.
2. For each, draft ONE concrete proposal: the distilled insight to add (a line or two, not a copy of the whole recap), exactly where in the note, and the cross-`[[link]]` to set.
3. Show the proposals to me first, hypothesis-style. I approve in bulk or one by one.
4. Apply ONLY what I approved. FILL existing notes.

**Nothing enters a living note without my explicit "yes".** This is the law, not a preference:
- A concept with no page yet: only PROPOSE the page; a red `[[link]]` is a marker, never a file. Wait for my "create it".
- Weave only what the analysis actually said, attributed: invent no motive, no narrative, no synthesis I didn't produce (source law).

**Red flags: STOP, you are about to break the law:**
- "It's an obvious add, I'll just write it" → no. Propose it.
- "I'll edit the note now and mention it after" → no. Approval comes first.
- "It's just a wikilink from the recap, so the target is fine to touch" → no. Editing the TARGET note needs approval.
- "I'll spin up a quick page for this concept" → no. Propose; wait for "create it".

## Rules
- Faithful, not creative. Preserve the original wording: this is an archive, not a rewrite.
- One recap = one note. Don't bundle multiple analyses unless I ask.
- Saved content stays in its original language.
- After archiving, report the path and topic in one line, in my language. Then run the second pass: proposing weaves is the only thing that follows.
