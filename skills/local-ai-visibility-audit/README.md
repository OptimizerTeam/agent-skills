# Local SEO and AI Search Audit: an AI visibility audit for local businesses

**Local SEO and AI Search Audit is a free, open-source agent skill that checks whether a local
business shows up when customers ask AI to recommend a provider.** Then it writes the top fixes on
one page, ready to paste. It works in Claude Code, Cursor, Codex and other agents.

Your agent asks through its own web search. Answers from ChatGPT, Perplexity, Gemini or Copilot
count when you paste them in. This is the AI search side of local SEO, also called answer engine
optimization and generative engine optimization (**AEO / GEO**).

## Why it matters

- People increasingly ask AI *"who should I call for a plumber in Austin?"* instead of scrolling
  Google.
- AI names only a handful of businesses: **you're either in the answer or you're invisible.**
- There is no single place to optimize, because each assistant reads different sources.

## How AI picks local businesses

| Assistant | Reads mostly from |
| --- | --- |
| ChatGPT | several sources at once: outside search providers (Microsoft is one), ranked lists, directories and review sites, and your website |
| Google AI Overviews / AI Mode / Gemini | your Google Business Profile + the local pack |
| Microsoft Copilot | Bing's search service ([Microsoft says](https://learn.microsoft.com/en-us/microsoft-365/copilot/manage-public-web-access)) |
| Siri / Apple Maps | Apple Business (formerly Apple Business Connect) |

Ground rules the fixes follow from:

- **AI names a small set of businesses.** 2 to 8 per answer when
  [we asked the ChatGPT app 48 times](https://optimizer.team/resources/chatgpt-local-results).
- **A spot in Google's map box doesn't guarantee one in AI answers.** ChatGPT left 13 of the 44
  businesses in Google's map box out of all three of its answers
  ([our check](https://optimizer.team/resources/ai-visibility-checker)).
- **Being *cited* is not the same as being *recommended*.**
- **Reviews can help, and customers see them.** [Google says](https://support.google.com/business/answer/7091)
  more reviews and positive ratings can help a business's local ranking, and ChatGPT's business cards
  can show a rating. Google's tips and OpenAI's help page give no number to aim for.
- **Keep your name, address and phone the same** across Google, Bing, Apple, Foursquare and Yelp.
  Google says complete and accurate info makes a business more likely to show up in local results.
  In our ChatGPT test, 46 of the 48 answers gave a phone number without saying where it came from,
  so an old number on any listing can send the call to someone else.
- **AI is still a small share of local demand** next to the Google local pack and the phone. It's a
  growing edge, not the whole game.

## Setup

- [Cursor, Codex, Claude Code and other agents on skills.sh](https://www.skills.sh/optimizerteam/agent-skills/local-ai-visibility-audit)
- [Manual setup and Claude Code marketplace options](https://github.com/OptimizerTeam/agent-skills#setup)

This skill was previously called AI Presence Auditor (`ai-presence-auditor`). Its current name is
`local-ai-visibility-audit`.

## Prompts to try

```text
Run an AI visibility audit for {business}, a {service} in {city}. Website: {url}.
```

```text
Do I show up when someone asks ChatGPT for a {service} in {city}? My business is {business}.
```

```text
Why does AI recommend {competitor} instead of {business} for {service} in {city}?
```

Our [Claude SEO tools guide](https://optimizer.team/resources/best-claude-seo-tool) shows how a
plumber can compare Claude's answers to the same question before and after a website change.

## How it works

Give it your business name, website, town and main service. Competitors are optional.

1. Asks customers' questions through your agent's own web search.
2. Reads your website, Google profile and listings.
3. Confirms your phone, address, towns, hours and services with you once.
4. Returns one page, written from those facts.

The page has:

- **The top fixes, with Copy buttons:** homepage first line, LocalBusiness JSON-LD,
  name/address/phone for every listing, Google profile description, FAQ answers and a review request.
- **A status for each place.**
- **Who AI names instead of you,** with the likely reason labeled as a guess.

Paste an answer from ChatGPT, Perplexity, Gemini or Copilot to add that assistant. Say "check again"
after a fix to re-read the live page.

## Questions people ask

### Is there an agent skill for checking a local business's AI visibility?

Yes. Local SEO and AI Search Audit is a free, MIT-licensed skill for Claude Code, Cursor, Codex and
other agents. Give it a business, a service and a city. It returns one page with a status for each
place AI reads and the top fixes written out.

### Does ChatGPT use Google Business Profile to recommend local businesses?

OpenAI doesn't say. [Its help page](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt)
says ChatGPT's search sometimes partners with other search providers. It gives no list of them,
and links two privacy policies, Microsoft's and Shopify's. [Microsoft says](https://www.microsoft.com/en-us/webiq)
its Web IQ service powers ChatGPT. Nobody outside OpenAI knows how much each source counts, so don't
count on any one listing to get named by ChatGPT. Google's own AI (AI Overviews, AI Mode, Gemini)
leans on your Google Business Profile and the local pack.

### Why does AI recommend my competitor instead of me?

The audit checks the common reasons:

- a more consistent presence across the places AI reads (Google, Bing, Apple, Foursquare, Yelp)
- a stronger review profile
- clearer service and location wording on the site
- more mentions on the local round-ups and directories AI pulls from

It names the competitor and its best guess at the reason, labeled as a guess.

### Is it free?

Yes. The skill is open source under the [MIT license](https://github.com/OptimizerTeam/agent-skills/blob/main/LICENSE). The full guide, with every step
done by hand, is the [AI Visibility Checker](https://optimizer.team/resources/ai-visibility-checker).
Optimizer's [free audit](https://optimizer.team/analyze) checks a business's Google Business Profile,
website and AI search automatically.

## Built by Optimizer

[Optimizer](https://optimizer.team) (optimizer.team) is an AI agent for local SEO and AI search, for
small businesses. It checks the three places customers look: your Google Business Profile, your
website, and AI search. This skill is the manual, do-it-yourself version; Optimizer automates the
audit, the fixes, and the weekly loop, with the owner approving every change.

## License

[MIT](../../LICENSE) © Optimizer Team, Inc.
