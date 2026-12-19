# Agent skills for local SEO and AI search

**Local SEO and AI Search Audit is a free, open-source (MIT) agent skill that runs an AI visibility
audit for a local business.** It reads the business's website, Google profile and listings, asks
customers' questions through your agent's own web search to see who gets named, confirms your facts
once, then hands back one page with the top fixes written and ready to paste. Answers from ChatGPT,
Perplexity, Gemini or Copilot count when you paste them in. It works in Claude Code, Cursor, Codex and any other agent that loads `SKILL.md` skills. Published by
**[Optimizer](https://optimizer.team)** (optimizer.team).

[![skills.sh](https://skills.sh/b/OptimizerTeam/agent-skills)](https://skills.sh/OptimizerTeam/agent-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Works with Claude Code, Cursor and Codex](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cursor%20%7C%20Codex-informational)](#setup)

## Setup

- [Cursor, Codex, Claude Code and other agents on skills.sh](https://www.skills.sh/optimizerteam/agent-skills/local-ai-visibility-audit)
- [Manual setup for Claude Code](https://optimizer.team/resources/ai-visibility-checker#the-free-tool-local-seo-and-ai-search-audit)
- [Claude Code marketplace guide](https://code.claude.com/docs/en/discover-plugins#add-a-marketplace)
  for the `OptimizerTeam/agent-skills` repository and the `local-ai-visibility-audit@optimizer` plugin.

## Try the audit

```text
Run an AI visibility audit for {business}, a {service} in {city}. Website: {url}.
```

## Available skills

### [local-ai-visibility-audit](./skills/local-ai-visibility-audit)

Checks whether a local or home-service business shows up when customers ask AI to recommend a
provider (your agent asks through its own web search; paste answers from ChatGPT, Perplexity, Google
AI, Gemini or Copilot to add them), then writes the top fixes, ready to paste, across the places AI
reads (Google Business Profile, Bing Places, Apple Business, Foursquare,
Yelp).

**Use when:**

- Auditing whether a business appears in AI answers (AEO / GEO)
- Answering "do I show up in ChatGPT?" or "why does AI recommend my competitor?"
- Finding the highest-impact fixes to get recommended by AI

Full guide, with every step done by hand: [AI Visibility Checker](https://optimizer.team/resources/ai-visibility-checker).

## Privacy

The skill is a set of instructions with no server behind it, so Optimizer receives nothing when you
run it. Your agent does the work. It reads public listings and pages about the business, asks the buyer
questions through its own web search, and reads any answers you paste from other assistants
(ChatGPT, Perplexity, Gemini, Google's AI, Copilot). Your agent's search provider and any assistant
you ask handle what's sent to them under their own privacy policies. The skill stores nothing on a
server. It writes its result as one page: an artifact in Claude's apps, or an HTML file in your
working folder in Claude Code and other agents. What your agent keeps beyond that depends on your
agent.

## About Optimizer

[Optimizer](https://optimizer.team) is an AI agent for local SEO and AI search, for small businesses.
It checks the three places customers look (your Google Business Profile, your website, and AI search)
and hands over evidence-backed fixes that the owner approves before anything changes. A product of
Optimizer Team, Inc.

## License

[MIT](./LICENSE) © Optimizer Team, Inc.
