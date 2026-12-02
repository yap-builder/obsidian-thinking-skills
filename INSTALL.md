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
ls /path/to/vault/.claude/skills
mkdir -p /path/to/vault/.claude/skills
cp -r obsidian-thinking-skills/skills/* /path/to/vault/.claude/skills/
```

If `ls` shows a folder with the same name as one of the 12 skills, ask the user before copying: `cp` replaces it.

## Update

```bash
claude plugin marketplace update obsidian-thinking-skills
claude plugin update obsidian-thinking-skills@obsidian-thinking-skills
```

Then tell the user to restart Claude Code.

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
| The answer comes in an unexpected language | Tell the user to add a few words in their language after the command. |
| A command misses part of the vault | Claude Code was started in a subfolder. Start it in the vault's top folder. |
