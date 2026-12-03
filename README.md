# Souvik Dey (`imsovikde`)

Independent builder working on Indian regulatory data infrastructure, cryptographic document verification, and agent-first tooling.

## Featured Open-Source Ecosystem

| Project | Role | Target |
| :--- | :--- | :--- |
| [RBI Regulatory Archive (1991-2026)](https://github.com/imsovikde/rbi-regulatory-archive-1991-2026) | 88,368 Reserve Bank of India releases in SHA-256-verified GitHub-Flavored Markdown with statutory graphs, 256 URL lookup shards, and `llms.txt` | GitHub (`Apache-2.0`) |
| [RBI Archive Portal and Remote MCP](https://rbi-archive.pages.dev) | Browser BM25F regulatory search, point-in-time circular validity checker, judicial citation formatter, and Streamable HTTP MCP server (`/mcp`) | Cloudflare Pages / MCP |
| [rbi-doc-mcp (`npm`)](https://www.npmjs.com/package/rbi-doc-mcp) | Offline-capable local `stdio` MCP server and CLI (`npx rbi-doc-mcp --local`) querying static BM25F shards and GitHub/Hugging Face mirrors | npm CLI |
| [Hugging Face Source PDF Mirror](https://huggingface.co/datasets/imsovikde/rbi-regulatory-archive-1991-2026) | Byte-identical untouched RBI source PDF dataset synchronized with the repository conversion ledger | Hugging Face |

## Quick MCP Integration

- Hosted Streamable HTTP endpoint: `https://rbi-archive.pages.dev/mcp`
- Offline stdio CLI: `npx rbi-doc-mcp --local`
- Companion Gists: [Python URL-shard and circular lookup helper](https://gist.github.com/imsovikde/02ddfa13fc1e20d2701d909b35893398) and [MCP client JSON configs](https://gist.github.com/imsovikde/941086d5423be658a98407aa6a526732)

Contact: `imsovikde@gmail.com` | Sponsor: [GitHub Sponsors](https://github.com/sponsors/imsovikde)
