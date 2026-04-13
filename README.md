# github-architecture-research

An MCP server that researches real-world GitHub implementations and generates an actionable architectural build plan for your project idea — with tradeoffs, failure modes, and MVP vs. scaling guidance.

---

## What It Does

Instead of Googling "how to build X" and getting blog posts, this tool searches production GitHub repositories, reads their actual code structure and dependencies, and synthesizes a structured architectural report covering:

- **Key takeaways** from across 10–20 production repos
- **2–3 architectural approaches** with explicit tradeoffs and failure modes
- **A project build plan** broken into stages, each tagged as MVP / scaling / future
- **Reusable patterns** you can directly apply
- **What GitHub research can't tell you** — so you know where your own thinking is required

---

## How It Works

```
You describe a project idea
         │
         ▼
Claude (guided by MCP prompt)
         ├─ search_repos         → GitHub Search API (3 rounds: topic tags + behavior keywords)
         ├─ get_repo_overview    → README + metadata for each candidate
         ├─ get_repo_structure   → file tree of selected repos
         └─ get_file             → package.json / go.mod / requirements.txt / etc.
         │
         ▼
Claude synthesizes findings into a markdown architectural report
```

The MCP server provides **data** (GitHub API tools + prompt template). Claude provides **intelligence** (pattern extraction, synthesis, recommendations).

---

## Prerequisites

**GitHub Personal Access Token**
- Type: Classic PAT or Fine-grained PAT
- Scopes needed: **none** (public repo access only, read-only)
- Without token: 60 API requests/hour (runs out quickly)
- With token: 5,000 requests/hour
- [Create one here](https://github.com/settings/tokens)

---

## Installation

### Claude Desktop

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "github-architecture-research": {
      "command": "npx",
      "args": ["-y", "github-architecture-research"],
      "env": {
        "GITHUB_TOKEN": "ghp_your_token_here"
      }
    }
  }
}
```

**Config file location:**
- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`

### Claude Code

```bash
claude mcp add github-architecture-research npx -y github-architecture-research
```

Then set your token in the environment:

```bash
export GITHUB_TOKEN=ghp_your_token_here
```

Or add it to your shell profile (`.bashrc`, `.zshrc`) to persist across sessions.

---

## Usage

1. Open Claude Desktop or Claude Code
2. Type `/github-architecture-research:architecture_research`
3. Describe your project idea when prompted

**Example prompts:**
- *"A SaaS platform for scheduling social media posts with a team collaboration feature"*
- *"A web scraper that extracts business leads from Google Maps and exports to CSV"*
- *"A real-time multiplayer whiteboard app with cursor presence"*

Claude will autonomously search GitHub, analyze 10–20 production repos, and return a full architectural report — no follow-up questions needed.

---

## Output

The report is structured markdown, always starting with the most important findings:

| Section | What it covers |
|---|---|
| 🔑 Key Takeaways | Top cross-repo lessons before writing any code |
| 🏗️ Recommended Architecture | Opinionated recommendation + data flow diagram |
| ⚖️ Approaches Considered | 2–3 alternatives with failure modes and tradeoffs |
| 🗺️ Project Build Plan | Stages tagged MVP / scaling / future, each with alternatives, key decisions, and failure modes |
| ♻️ Reusable Patterns | Directly applicable patterns with when/when-not-to-use |
| 🚀 Where to Start | Concrete first step grounded in the research |
| 🚫 What Research Can't Tell You | Gaps that require your own domain knowledge |

---

## Tools Exposed

| Tool | Description |
|---|---|
| `search_repos` | Search GitHub with topic tags and behavior keywords. Auto-applies 2-year recency filter and 10-star minimum. |
| `get_repo_overview` | Fetch README + metadata (stars, language, topics, license) for a repo |
| `get_repo_structure` | List files and folders at any path within a repo |
| `get_file` | Read the raw content of any file (package.json, go.mod, etc.) up to 1 MB |

---

## Local Development

```bash
git clone https://github.com/teresaxu-ai/github-architecture-research.git
cd github-architecture-research
npm install
cp .env.example .env  # add your GITHUB_TOKEN
npm run build
node dist/index.js
```

**Dev mode (no build step):**
```bash
npm run dev
```

---

## Running Cost

- **Hosting**: $0 — runs locally via stdio transport
- **GitHub API**: Free within rate limits
- **Claude tokens per analysis**: ~$0.10–$0.30 (Sonnet) — GitHub API returns clean JSON, not HTML, so token usage is efficient

---

## Contributors

<!-- ALL-CONTRIBUTORS-LIST:START -->
| | |
|---|---|
| [<img src="https://github.com/teresaxu-ai.png" width="60px;"/><br /><sub><b>teresaxu-ai</b></sub>](https://github.com/teresaxu-ai) | Author & Maintainer |
<!-- ALL-CONTRIBUTORS-LIST:END -->

---

## License

MIT
