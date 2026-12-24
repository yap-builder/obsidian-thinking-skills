# Install obsidian-thinking-skills

For AI agents installing this for a user. Target: Claude Code. The plugin holds 12 skills: think, decide, devil, angel, choose, chain, drill, connect, next, attack, teachback, save.

## Install

1. Run `claude --version`. If it prints no version, Claude Code isn't installed: stop and tell the user.
2. Run `claude plugin marketplace add yap-builder/obsidian-thinking-skills`.
   Expected: `✔ Successfully added marketplace: obsidian-thinking-skills`
3. Run `claude plugin install obsidian-thinking-skills@obsidian-thinking-skills`.
   Expected: `✔ Successfully installed plugin: obsidian-thinking-skills@obsidian-thinking-skills (scope: user)`
4. Check: `claude plugin details obsidian-thinking-skills` shows `Skills (12)`.
5. Tell the user to restart Claude Code, start it in their vault folder (`cd /path/to/vault && claude`) and type `/think`.

## Copy instead of the plugin

If the user doesn't want a plugin, copy the skills into their vault. They then load only when Claude Code runs in that folder.

```bash
git clone https://github.com/yap-builder/obsidian-thinking-skills.git
mkdir -p /path/to/vault/.claude/skills
ls /path/to/vault/.claude/skills
cp -Rn obsidian-thinking-skills/skills/* /path/to/vault/.claude/skills/
```

`-n` never replaces a file the user already has. If `ls` shows a folder with the same name as one of the 12 skills, that skill was not installed: tell the user, and don't delete or replace theirs unless they say so. (On macOS `cp` exits with code 1 when it skipped a file. That is expected.)

## Update

```bash
claude plugin marketplace update obsidian-thinking-skills
claude plugin update obsidian-thinking-skills@obsidian-thinking-skills
```

Then tell the user to restart Claude Code.

If the skills were copied instead: `cp -Rn` does not update files that exist. Delete only the folders that came from this repo, never a skill of the user's own with the same name, then copy again. Ask the user before deleting.

## Remove

```bash
claude plugin uninstall obsidian-thinking-skills@obsidian-thinking-skills
claude plugin marketplace remove obsidian-thinking-skills
```

## Problems

| What you see | What to do |
| --- | --- |
| `/think` is not found after install | Restart Claude Code, then check `claude plugin list`. |
| Another skill runs for `/think` or another name | The name is taken. Use the long form, `/obsidian-thinking-skills:think`. |
| The answer comes in an unexpected language | Add a line like `Always answer me in English.` (in the user's language) to `CLAUDE.md` in the vault's top folder; create the file if there is none. |
| A command misses part of the vault | Claude Code was started in a subfolder. Start it in the vault's top folder. |
