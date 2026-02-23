# scite Research Assistant — Claude Skill

A [Claude Skill](https://code.claude.com/docs/en/skills) that teaches Claude to effectively search and analyze scientific literature using the [scite MCP server](https://scite.ai/mcp).

## What It Does

This skill guides Claude to:

- **Search scientific literature** across 1.4B+ citations with 20+ filters
- **Interpret Smart Citations** — the actual text of how papers cite each other, classified as supporting, contrasting, or mentioning
- **Fact-check scientific claims** by comparing evidence from citing papers
- **Verify references** and check for retractions, corrections, or expressions of concern
- **Read paper full text** via excerpts from open access papers
- **Present findings** with proper academic citations

## Prerequisites

- A [scite Premium or Enterprise subscription](https://scite.ai/pricing)
- The scite MCP server connected via [Claude's MCP Directory](https://claude.com/connectors) or configured manually at `https://api.scite.ai/mcp`

## Installation

### Claude Desktop / Claude.ai

1. Connect to the **scite** MCP server from the [MCP Directory](https://claude.com/connectors)
2. The skill will be available automatically

### Claude Code (local)

Copy the skill into your Claude skills directory:

```bash
mkdir -p ~/.claude/skills/scite-research-assistant
cp SKILL.md ~/.claude/skills/scite-research-assistant/
```

Or for a specific project:

```bash
mkdir -p .claude/skills/scite-research-assistant
cp SKILL.md .claude/skills/scite-research-assistant/
```

## Example Prompts

- "What does recent research say about the effectiveness of cognitive behavioral therapy for insomnia?"
- "Is it true that intermittent fasting improves cardiovascular health? Here's the paper: 10.1056/NEJMoa1905670"
- "Find highly-cited papers about CRISPR gene therapy that have contrasting citations"
- "Can you check if these references are real and correctly cited? [list of DOIs]"
- "I want to understand the methods and results of this paper: 10.1038/s41586-020-2012-7"

## Links

- [scite.ai](https://scite.ai)
- [scite MCP Documentation](https://scite.ai/mcp)
- [scite API Docs](https://api.scite.ai/docs)
- [Claude Skills Documentation](https://code.claude.com/docs/en/skills)

## License

MIT
