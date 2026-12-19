# Agent skills for local SEO and AI search

**Local SEO and AI Search Audit is a free, open-source (MIT) agent skill that runs an AI visibility
audit for a local business.** You get one page with the top fixes written and ready to paste.
Published by [Optimizer](https://optimizer.team).

[![skills.sh](https://skills.sh/b/OptimizerTeam/agent-skills)](https://skills.sh/OptimizerTeam/agent-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Works with Claude Code, Cursor and Codex](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cursor%20%7C%20Codex-informational)](#setup)

## What it does

- **Asks what customers ask.** Your agent runs the questions through its own web search to see who
  gets named.
- **Reads what's public.** Your website, Google profile and listings (Bing Places, Apple Business,
  Foursquare, Yelp).
- **Confirms your facts once.** Phone, address, hours, towns and services, before it writes anything.
- **Writes the fixes.** One page, ready to paste, that also shows who AI names instead of you.

Answers from ChatGPT, Perplexity, Gemini or Copilot count when you paste them in.

## Setup

Works in Claude Code, Cursor, Codex and any other agent that loads `SKILL.md` skills.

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
provider, then writes the top fixes for the places AI reads.

**Use when:**

- Auditing whether a business appears in AI answers (AEO / GEO)
- Answering "do I show up in ChatGPT?" or "why does AI recommend my competitor?"
- Finding the highest-impact fixes to get recommended by AI

Full guide, with every step done by hand: [AI Visibility Checker](https://optimizer.team/resources/ai-visibility-checker).

## Privacy

The skill is a set of instructions with no server behind it, so Optimizer receives nothing when you
run it.

Your agent does the work. It reads public listings and pages about the business, asks the buyer
questions through its own web search, and reads any answers you paste from other assistants
(ChatGPT, Perplexity, Gemini, Google's AI, Copilot). Your agent's search provider and any assistant
you ask handle what's sent to them under their own privacy policies.

The skill stores nothing on a server. It writes its result as one page: an artifact in Claude's
apps, or an HTML file in your working folder in Claude Code and other agents. What your agent keeps
beyond that depends on your agent.

## About Optimizer

[Optimizer](https://optimizer.team) is an AI agent for local SEO and AI search, for small businesses.
It checks the three places customers look (your Google Business Profile, your website, and AI search)
and hands over evidence-backed fixes that the owner approves before anything changes. A product of
Optimizer Team, Inc.

## License

[MIT](./LICENSE) © Optimizer Team, Inc.
