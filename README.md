# Agent skills for local SEO and AI search

**Local SEO and AI Search Audit is a free, open-source (MIT) agent skill that runs an AI visibility
audit for a local business.** It checks whether the business gets named when customers ask ChatGPT, Perplexity,
Gemini, Google's AI Overviews or Copilot who to hire, then returns a prioritized list of fixes. It
works in Claude Code, Cursor, Codex and any other agent that loads `SKILL.md` skills. Published by
**[Optimizer](https://optimizer.team)** (optimizer.team).

[![skills.sh](https://skills.sh/b/OptimizerTeam/agent-skills)](https://skills.sh/OptimizerTeam/agent-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Works with Claude Code, Cursor and Codex](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cursor%20%7C%20Codex-informational)](#install)

## Install

```bash
npx skills add OptimizerTeam/agent-skills
```

Or as a Claude Code plugin, inside Claude Code:

```text
/plugin marketplace add OptimizerTeam/agent-skills
/plugin install local-ai-visibility-audit@optimizer
```

Then ask your agent:

```text
Run an AI visibility audit for {business}, a {service} in {city}. Website: {url}.
```

## Available skills

### [local-ai-visibility-audit](./skills/local-ai-visibility-audit)

Checks whether a local or home-service business shows up when customers ask AI assistants (ChatGPT,
Perplexity, Google AI, Gemini, Copilot) to recommend a provider, then returns a prioritized list of
fixes across the places AI reads (Google Business Profile, Bing Places, Apple Business, Foursquare,
Yelp).

**Use when:**

- Auditing whether a business appears in AI answers (AEO / GEO)
- Answering "do I show up in ChatGPT?" or "why does AI recommend my competitor?"
- Finding the highest-impact fixes to get recommended by AI

Full guide, with every step done by hand: [AI Visibility Checker](https://optimizer.team/resources/ai-visibility-checker).

## Privacy

The skill is a set of instructions with no server behind it, so Optimizer receives nothing when you
run it. Your agent does the work. It reads public listings and pages about the business, and, where it
can, asks the AI assistants you choose (ChatGPT, Perplexity, Gemini, Google's AI, Copilot) the buyer
questions. Those services handle what's sent to them under their own privacy policies. The skill
stores nothing; what your agent keeps depends on your agent.

## About Optimizer

[Optimizer](https://optimizer.team) is an AI agent for local SEO and AI search, for small businesses.
It checks the three places customers look (your Google Business Profile, your website, and AI search)
and hands over evidence-backed fixes that the owner approves before anything changes. A product of
Optimizer Team, Inc.

## License

[MIT](./LICENSE) © Optimizer Team, Inc.
