# jj-workflow

A Claude Code plugin that teaches Claude to prefer jj (Jujutsu) over git in jj-enabled repositories.

## Features

- **Automatic detection**: Claude checks for `.jj` directory and uses jj commands only in jj repos
- **Preferred workflow**: Uses `jj describe` + `jj new` pattern instead of `jj commit`
- **PR workflow**: Pushes with `jj git push -c @ --allow-new` for creating PRs
- **Config import**: `/jj:config` command reads your jj aliases and saves them to CLAUDE.md

## Installation

```bash
# Install from local directory
claude --plugin-dir /path/to/jj-claude-code-plugin
```

Or copy to your Claude plugins directory.

## Usage

### Automatic jj Detection

When working in a repository with a `.jj` directory, Claude will automatically:
- Use `jj status` instead of `git status`
- Use `jj describe -m "msg"` + `jj new` instead of `git commit`
- Use `jj git push -c @ --allow-new` for pushing PRs
- Use `jj diff`, `jj log`, etc. for all version control operations

### Import Your Config

Run the `/jj:config` command to import your aliases:

```
/jj:config
```

This reads `~/.config/jj/config.toml`, extracts your custom aliases and revset aliases, and saves them to CLAUDE.md in the current project.

## Components

### Skill: jj-workflow

Provides Claude with knowledge about:
- jj command equivalents for common git operations
- The describe + new workflow
- PR creation with bookmarks
- When to consult Context7 docs for complex operations

### Command: /jj:config

Reads your jj configuration and persists relevant settings to CLAUDE.md:
- Custom command aliases
- Revset aliases

## License

MIT
