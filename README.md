# obsidian-thinking-skills

**Claude Code skills that read your Obsidian vault and help you think a decision through: where you stand, what is at stake, the strongest case against your plan, and one action for today.**

Twelve commands for Claude Code. Each one reads your notes, answers from them with sources, and marks a guess as a guess. They don't decide for you.

Here is `/next` on a test vault of a made-up backend developer (35 notes: a job offer with a deadline, an open source side project, a lease, money):

> - **Action:** Write and send Tom at Quarry a short email with two questions. First, does the IP clause apply to logpipe, an open-source side project, and can they carve it out in writing? Second, can you see the runway numbers?
> - **Why this one:** Tom's reply is the only thing here that depends on someone else. The Quarry decision is due Dec 5, and the logpipe, base-salary and runway questions can't be settled until he answers. Every day you wait comes straight out of the time you have to decide.
> - **First step:** Open a blank email to Tom and write three sentences. Say you're serious about the offer. Quote the IP clause as it appears in the contract. Ask for a logpipe exclusion and for the runway figure. Send it within 10 minutes, without polishing it.
>
> **What would change the pick:** the lease notice is due tomorrow (Nov 30). If your lease auto-renews and you'd be locked in until 2027-02-28, take 5 minutes to find the renewal terms in the contract first. The notes don't say what happens if you miss the deadline. If missing it only means staying, the email to Tom comes first. If missing it means a costly lock-in, the lease comes first.

## Why

Notes pile up faster than anyone rereads them. When a decision comes, what you need is often spread across daily notes, project pages and half-finished lists. These commands read the vault and answer from it: what is pressing, what the notes say for and against, which facts are checked and which are guesses. When the notes say nothing about something, the answer says so.

They are plain text: twelve `SKILL.md` files, no scripts. You need Claude Code and nothing else, no other keys or accounts.

## Who it's for

People who keep their work and life in an Obsidian vault and use Claude Code. Obsidian doesn't need to be open, and any folder of Markdown notes works the same way.

## Commands

| Command | What it does |
| --- | --- |
| `/think` | Reads every area of your vault: where you stand, what's pressing, what you're avoiding. |
| `/decide` | Frames one open decision: what's at stake, forces for and against, blind spots, a recommendation. |
| `/devil` | Attacks a plan you're leaning toward and catches self-deception and wishful thinking. |
| `/angel` | Judges an attack, from `/devil` or any criticism you bring: what holds, what's a guess, what survived. |
| `/choose` | Makes you choose, at the end of the chain or on any fork you keep putting off: the facts, the options one line each, then a stop until you answer. |
| `/chain` | Runs think, decide, devil, angel and choose in order, one phase at a time, stopping where you weigh in. |
| `/drill` | Develops one idea on its own terms, without sweeping the whole vault. |
| `/connect` | Finds links across areas of your life, leverage and conflicts that no note writes down. |
| `/next` | One action right now, for when everything matters and nothing moves. |
| `/attack` | Stress-tests a decision you've already made, in three rounds of helper agents, each stronger than the last. |
| `/teachback` | A skeptic who hasn't seen your project makes you explain it cold, in writing, one question at a time. |
| `/save` | Saves the last analysis as a note in your vault, word for word. |

### What comes after what

`/chain` is the main path: think, then decide, devil, angel and choose. You can also run these five yourself, one at a time, in this order or any other. The rest work on their own: `/drill` to go deep on one idea, `/connect` for links across areas, `/next` when you're stuck, `/attack` after you've decided, `/teachback` to explain your own project. `/save` keeps any result as a note.

## Install

If your agent can install it for you, send it this prompt:

```text
Install the Claude Code plugin from https://github.com/yap-builder/obsidian-thinking-skills. Run `claude plugin marketplace add yap-builder/obsidian-thinking-skills`, then `claude plugin install obsidian-thinking-skills@obsidian-thinking-skills`, then tell me to restart Claude Code.
```

To do it yourself, run these in a terminal:

```bash
claude plugin marketplace add yap-builder/obsidian-thinking-skills
claude plugin install obsidian-thinking-skills@obsidian-thinking-skills
```

Inside Claude Code you can type `/plugin marketplace add yap-builder/obsidian-thinking-skills`, then `/plugin install obsidian-thinking-skills@obsidian-thinking-skills` and confirm in the panel that opens. Restart Claude Code afterwards.

To update:

```bash
claude plugin marketplace update obsidian-thinking-skills
claude plugin update obsidian-thinking-skills@obsidian-thinking-skills
```

Without the plugin system, you can copy the skills into your vault. They then work only when Claude Code runs in that vault:

```bash
git clone https://github.com/yap-builder/obsidian-thinking-skills.git
mkdir -p /path/to/your/vault/.claude/skills
cp -r obsidian-thinking-skills/skills/* /path/to/your/vault/.claude/skills/
```

Copying replaces any folder with the same name, so first check that you don't already have skills there called `think`, `next`, `save` and so on.

For agents: exact steps, checks and errors are in [INSTALL.md](INSTALL.md).

## Usage

Open a terminal in your vault folder and start Claude Code there. The commands read the folder Claude Code runs in.

```bash
cd /path/to/your/vault
claude
```

Then type a command. Words after it aim the command:

```text
/think
/decide take the new job offer or stay
/devil I'll pause the side project for three months
/next
```

Some commands, like `/decide`, offer options from your notes when you give no topic, and wait for you to pick one.

If a name is already taken by another command you have, use the long form, for example `/obsidian-thinking-skills:think`.

## What it reads and writes

- The commands that look across the vault skip `.obsidian/` and templates. Everything they read goes to Claude as part of the session, like any file Claude Code reads.
- Only `/save` is meant to write. It creates a new note in `recaps/` (or a folder you name), never overwrites a file, and changes other notes only after you say yes. In our tests the vault stayed unchanged except for the notes `/save` added.
- `/attack` starts helper agents: 10 on Haiku, then 6 on Sonnet, then a four-round duel on Opus. It stops between rounds and asks before going on, so you can end early. A full run uses more of your plan than the other commands.

## Tested

- Claude Code 2.1.332 on macOS, main model Sonnet 5.5, November 2026: all 12 commands ran on the made-up vault above. `/attack` ran its helpers on Haiku, Sonnet and Opus.
- Claude Code 2.1.334, December 2026: the plugin installed from a local copy of this repo into an empty Claude Code config, with all 12 skills found. Loaded as a plugin, the short names, the long names and `/chain`'s phases all worked.
- Not tested: large vaults (thousands of notes), main models other than Sonnet, Windows and Linux.

## Limits

- Language: the commands answer in the language you write in. If you type only the command, the answer language can change from run to run. Write a few words in your language, or tell Claude your language in your `CLAUDE.md`.
- The answers are only as good as the notes. A thin vault gets a thin answer, and the commands are told to say so instead of filling gaps. They can still miss a link that a careful reader would catch.
- Results depend on the model. The skills are plain instructions: a stronger model follows them closely, while a weaker one may skip a step.

## If something goes wrong

- A command isn't found: restart Claude Code, then check that `claude plugin list` shows `obsidian-thinking-skills`.
- A different command runs: something else already uses that name. Use the long form, `/obsidian-thinking-skills:<command>`.
- The answer is in the wrong language: add a few words in your language after the command.
- A command misses part of your vault: start Claude Code in the vault's top folder, not in a subfolder.

## License

MIT
