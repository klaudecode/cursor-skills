# Cursor Skills

Reusable [Cursor AI](https://cursor.com) agent skills. Drop into `~/.cursor/skills/` to use across all your projects.

## Skills

| Skill | Description |
|-------|-------------|
| [qa-code-review](qa-code-review/SKILL.md) | Thorough code review & QA audit — enforces single-pass completeness to minimize token waste |

## Setup

```bash
# Clone into your Cursor skills directory
git clone https://github.com/klaudecode/cursor-skills.git ~/.cursor/skills
```

Or copy individual skills:

```bash
# Copy a single skill
cp -r qa-code-review ~/.cursor/skills/
```

## How Skills Work

Cursor agent skills are markdown files (`SKILL.md`) that teach the AI agent specialized workflows. When you ask the agent to do something that matches a skill's description, it automatically reads and follows the instructions.

- **Personal skills** (`~/.cursor/skills/`) — available in all your projects
- **Project skills** (`.cursor/skills/`) — shared via the repo with your team

## Contributing

Add a new skill by creating a folder with a `SKILL.md` file. See the [Cursor docs](https://docs.cursor.com) for the full skill format.
