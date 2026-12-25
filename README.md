# transcript-to-okf

Zero-dependency, 100% offline CLI and Node.js ESM library to migrate existing voice and meeting transcripts from **Otter.ai (`.txt`), bracketed timestamp logs (`.txt`/`.md`), HiNotes (`.txt`), Notta (`.txt`), Microsoft Teams / Zoom (`.vtt`), and Whisper / SubRip (`.srt`)** into deterministic **Open Knowledge Format (`OKF v0.2`)** Markdown files for **Obsidian**, **Claude Desktop / Claude Code MCP**, and **Cursor**.

## Why This Exists

Switching away from per-minute or monthly cloud recorder subscriptions often leaves years of transcripts scattered across incompatible export formats (`Speaker 1  0:04`, `[00:01:12] Speaker:`, `WEBVTT`, `.srt`). `transcript-to-okf` normalizes speaker turns, timestamps, YAML frontmatter (`kind: session`, `speakers`, `duration_seconds`), and relational `[[People/...]]` / `[[Topics/...]]` wiki-links locally on your machine with zero network requests.

## Quick Start

```bash
# Run directly via npx (Node.js >= 18)
npx github:onemira-space/transcript-to-okf --in ./otter-exports --out ./ObsidianVault/Meetings

# Or install on macOS / Linux via Homebrew
brew tap onemira-space/tap
brew install transcript-to-okf
transcript-to-okf --in ./meeting.vtt --title "Q4 Architecture Review" --topic "Platform"
```

## Supported Export Formats (Auto-Detected)

| Source / Vendor | Typical Export | Auto-Detected Pattern |
| :--- | :--- | :--- |
| **Otter.ai** | `.txt` | `Speaker Name  0:04` blocks + Otter footer stripping |
| **Plaud Note / Plaud Desktop** | `.txt` / `.md` | `[00:01:12] Speaker 1: ...` timestamped lines |
| **HiNotes (HiDock P1 / H1) & Notta** | `.txt` | `Speaker (00:14): ...` or `Speaker 00:14` headers |
| **Microsoft Teams / Zoom** | `.vtt` | `WEBVTT` cues with `<v Speaker>...</v>` tags |
| **Sony / Philips / Whisper / MacWhisper** | `.srt` | SubRip cues with `[Speaker]:` or `Speaker:` prefixes |

## Related Open-Source Tools & Documentation

- **Documentation**: <https://onemira-space.github.io/transcript-to-okf/>
- **[`okf-wiki-mcp`](https://github.com/onemira-space/okf-wiki-mcp)** - Zero-dependency read-only offline Model Context Protocol (`MCP`) server & CLI for local OKF v0.2 and Obsidian Markdown meeting vaults (`brew install onemira-space/tap/okf-wiki-mcp` · [Docs](https://onemira-space.github.io/okf-wiki-mcp/)).
- **[`okf-markdown`](https://github.com/onemira-space/okf-markdown)** - Zero-dependency OKF v0.2 YAML frontmatter validator and `[[wiki-link]]` graph linter (`Node.js`, `Python`, `Rust`).

## License

MIT © OneMira Open Source
