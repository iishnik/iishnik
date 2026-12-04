# Artur Vakhitov

**AI Engineer · AI agents & automation.** I build AI agent systems and products that run in production 24/7, from idea to deploy, working with AI coding agents (Claude Code).
Based in Bali (UTC+8), working remote.

**Stack:** Python · TypeScript · Astro · Cloudflare Workers (D1, KV, R2) · Vercel · Telegram bots and Mini Apps · Telethon · FastAPI · SQLite · Playwright · LLM APIs (Claude, OpenAI) · multi-agent orchestration · launchd / Railway

---

## What I run in production

**🌴 [baliafisha.com](https://baliafisha.com): events guide for Bali, run by AI agents**
- 13 000+ static pages in 10 languages, rebuilt and deployed every hour
- 26 autonomous AI agents on a schedule: content, SEO, indexing, QA, fixes. Each works in its own git worktree with budget and time limits
- Every agent branch goes through a merge gate (build + tests) before it reaches `master`

**🤖 Bali Afisha bot: event aggregator**
- Collects events from public Telegram channels and venue websites; an LLM extracts, normalizes and deduplicates them
- Telegram bot + Mini App + bilingual newsletter

**🛠 [iishnik.com](https://iishnik.com): AI studio site**
- 840+ pages in 4 languages (incl. Arabic RTL), articles written and published by an autopilot
- Schema.org markup, auto-generated social covers, safe deploy that checks hashes of protected pages

**🏭 Content Factory: 19-agent pipeline** for social media content, from research to finished post

## How I work

I design the system and direct AI coding agents (Claude Code). My job is the architecture, the guardrails and keeping it running in production: agents work in isolated branches, every change passes automated gates, and people approve what leaves the system.

## Open source

- [og-cover-generator](https://github.com/iishnik/og-cover-generator): social cover images from Markdown frontmatter, with RTL support
- [deploy-guard](https://github.com/iishnik/deploy-guard): verify protected pages before and after a deploy, roll back on mismatch
- [claude-code-skills](https://github.com/iishnik/claude-code-skills): Claude Code skills for running AI agents unattended
- [ai-agents-in-production](https://github.com/iishnik/ai-agents-in-production): architecture notes from running 26 scheduled AI agents on a 13,000+ page site

---

Most of this code lives in private repositories because it runs real products.
Happy to walk through the architecture on a call.

[LinkedIn](https://www.linkedin.com/in/artur-vakhitov-ai) · [iishnik.com](https://iishnik.com)
