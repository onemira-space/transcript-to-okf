---
name: transcript-to-okf
description: Migrate Otter.ai, Zoom/Teams WebVTT, SRT, and timestamped speaker transcripts offline into Open Knowledge Format (OKF v0.2) Markdown for Obsidian, Claude MCP, and Cursor.
---

# transcript-to-okf Agent Skill

Run offline with zero cloud uploads:

```bash
npx github:onemira-space/transcript-to-okf --in ./exports --out ./vault/Sessions --topic "Client-Sync"
# or via Homebrew:
brew tap onemira-space/tap && brew install transcript-to-okf
```

Documentation: <https://onemira-space.github.io/transcript-to-okf/>
Companion MCP Server: <https://github.com/onemira-space/okf-wiki-mcp>
Schema Validator: <https://github.com/onemira-space/okf-markdown>
