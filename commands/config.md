---
description: Read jj config and save aliases to CLAUDE.md
allowed-tools: Read, Write, Edit, AskUserQuestion, Bash(test:*, cat:*)
argument-hint: [optional: path to config file]
---

# Read jj Configuration

Read the user's jj configuration file and extract custom aliases and revset aliases, then persist them to CLAUDE.md for future reference.

## Steps

1. **Locate config file**
   - If argument provided, use `$ARGUMENTS` as config path
   - Otherwise, use default: `~/.config/jj/config.toml`
   - Verify file exists before reading

2. **Read and parse config**
   - Read the TOML configuration file
   - Extract sections:
     - `[aliases]` - Custom command aliases
     - `[revset-aliases]` - Custom revset expressions
   - Ignore other sections (user, ui, git, etc.)

3. **Check CLAUDE.md**
   - Look for CLAUDE.md in current directory
   - If exists, check for existing `## jj Configuration` section
   - If section exists, use AskUserQuestion to confirm overwrite:
     - Question: "CLAUDE.md already has a jj configuration section. Overwrite it?"
     - Options: "Yes, replace it" / "No, keep existing"

4. **Update CLAUDE.md**
   - If CLAUDE.md doesn't exist, create it with jj section
   - If exists without jj section, append jj section
   - If exists with jj section and user approved, replace that section only

## Output Format

Add this section to CLAUDE.md:

```markdown
## jj Configuration

This project uses jj (Jujutsu) for version control. The user has the following custom configuration:

### Aliases

[List each alias with description of what it does]

### Revset Aliases

[List each revset alias with description]
```

## Example Output

```markdown
## jj Configuration

This project uses jj (Jujutsu) for version control. The user has the following custom configuration:

### Aliases

- `l` = `log` - Short alias for log
- `d` = `diff` - Short alias for diff
- `s` = `status` - Short alias for status

### Revset Aliases

- `trunk()` = `latest(remote_bookmarks())` - The main development line
- `mine` = `author(exact:"user@example.com")` - Changes by current user
```

## After Completion

Summarize what was found and saved:
- Number of aliases discovered
- Number of revset aliases discovered
- Location where config was saved (CLAUDE.md)
