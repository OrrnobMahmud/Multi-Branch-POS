# Multi-Branch POS

Local-first point of sale and inventory system for multi-branch Bangladeshi retail shops (grocery, stationery).

- Negotiated prices: the seller types the agreed price on every sale.
- Works offline at each branch; syncs to a central store on Cloudflare's free tier.
- Bangla UI, Bangla numerals, ৳.
- Owner checks every branch from his phone.

See [docs/SPEC.md](docs/SPEC.md) for the full build spec, and [CLAUDE.md](CLAUDE.md) for the rules every coding agent follows.

## Agentic setup (one time per computer)

The repo's `.claude/settings.json` enables these Claude Code plugins for this project:

| Plugin | What it does |
| --- | --- |
| `mattpocock-skills` | Engineering workflow: `/grill-me`, TDD, spec to GitHub issues |
| `cloudflare` | Workers, Wrangler and D1 best practices |
| `code-review` | Multi-agent pull request review |

Claude Code will say the plugins are enabled but not installed. Install them once, from this folder:

```bash
claude plugin marketplace add cloudflare/skills
claude plugin install mattpocock-skills@claude-plugins-official --scope project
claude plugin install code-review@claude-plugins-official --scope project
claude plugin install cloudflare@cloudflare --scope project
```

## GitHub automation

- `.github/workflows/claude-code-review.yml`: Claude reviews every pull request and comments on it.
- `.github/workflows/claude.yml`: mention `@claude` in an issue or PR comment to ask Claude to do something.

Both need, once:

1. Install the [Claude GitHub App](https://github.com/apps/claude) on this repo.
2. Run `claude setup-token` locally and save the token as a repo secret named `CLAUDE_CODE_OAUTH_TOKEN` (Settings > Secrets and variables > Actions). This uses your Claude subscription instead of paid API credits.
