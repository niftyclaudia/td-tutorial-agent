# TouchDesigner Tutorial Agent

This project is a Claude Code-powered tutorial system for learning TouchDesigner. The user is a beginner to TouchDesigner but an intermediate coder.

## How It Works

- The `/td-tutor` skill is the main interface. It reads the curriculum, tracks progress, and guides the learner step-by-step.
- Two MCP servers connect Claude to TouchDesigner:
  - **touchdesigner-docs**: Operator references, Python API docs, workflow patterns (always available)
  - **touchdesigner-live**: Live TD session control — create/modify nodes, read parameters, execute Python (requires TD to be open with the `.tox` component imported)

## Project Structure

- `curriculum/` — Lesson files organized by module (00-05). Each is a markdown file with frontmatter.
- `saved-tutorials/` — User's bookmarked tutorials (markdown, PDFs, links). The skill scans this folder and references relevant content during lessons.
- `projects/` — User's TouchDesigner project files (.toe).
- `progress/status.json` — Tracks completed lessons, current position, notes.
- `progress/journal.md` — Learning reflections and observations.
- `reference/` — Quick reference materials (cheatsheet, glossary, shortcuts, operator families).

## Conventions

- Lesson files use YAML frontmatter with `id`, `title`, `module`, `estimated_time`, `prerequisites`, and `tags`.
- Module folders are numbered `00-` through `05-` for sort order.
- The skill should always read `progress/status.json` before starting a session to resume where the learner left off.
- When the live TD MCP is not available, degrade gracefully to written instructions ("click here", "type this") instead of MCP commands.

## MCP Setup

### Documentation MCP (touchdesigner-docs)
Already configured in `.claude/settings.json`. Runs via npx, no setup needed.

### Live TD MCP (touchdesigner-live)
Requires one-time setup:
1. Download `touchdesigner-mcp-td.zip` from https://github.com/8beeeaaat/touchdesigner-mcp/releases
2. Import `mcp_webserver_base.tox` into your TouchDesigner project
3. The MCP server connects automatically when the component is running in TD
