---
type: source
tags: [ai-agents, claude-code, token-cost, model-routing, developer-tools]
updated: 2026-12-07
source_url: https://engineering.atspotify.com/2026/9/portal-by-spotify-cut-my-claude-code-token-usage-by-90
author: Dimitri Mazmanov
published: 2026-09-03
---

# Portal by Spotify Cut My Claude Code Token Usage by 90%

Source: [Spotify Engineering, Dimitri Mazmanov, 2026-09-03](https://engineering.atspotify.com/2026/9/portal-by-spotify-cut-my-claude-code-token-usage-by-90). Raw capture: [raw/portal-by-spotify-claude-code-token-usage.md](../../raw/portal-by-spotify-claude-code-token-usage.md).

## Summary

A Spotify product manager cuts [[claude-code]] token use by sending I/O-heavy work to a cheap worker model. Reading large files and writing boilerplate go to Gemini 2.5 Flash, running as declarative "modes" on [[portal-by-spotify]]; Claude keeps reasoning and editing and only sees the worker's summary. The routing is enforced by a Claude Code plugin called `shunt`. Its PreToolUse hooks block large file reads and redirect Claude to a delegation skill. This is an example of [[model-routing]].

## Key Takeaways

- **Most agent tokens are I/O, not reasoning.** That is the premise, and it makes reading files the obvious thing to offload.
- **Enforce routing with hooks, not instructions.** Rules in CLAUDE.md were "advisory, not enforced". A PreToolUse hook that blocks `Read` above a line threshold (default 350, set with `SHUNT_MIN_LINES`) made delegation reliable. Targeted reads with offset/limit, and piped shell commands, still pass through. This generalises beyond Portal.
- **Three layers:** hooks decide when to delegate, bash scripts (`bulk-read`, `code-write`) call the worker, and skills tell Claude how to use them.
- **The limits are stated honestly.** You can't delegate editing, because summaries lack reliable line numbers. You can't delegate reasoning: the worker missed a thread-safety bug that Claude caught. Each delegation adds 10–30 s, so small files aren't worth it.
- **The headline number is thin.** The "90%" is the mean saving on bulk reads only, across four scenarios in one Java monorepo. There are no per-scenario numbers, run counts, token-counting method, cost data or quality measurement, and no figure for code-write. The title's "my Claude Code token usage" overstates it, since total session savings are not reported.
- **It is also a product pitch.** It needs a Portal instance with AiKA enabled, and the article ends with a "Try Portal" link. The shunt source link points to a branch in a personal fork, while the install instructions use `spotify/portal-ai-plugins`.

## Connections

- [[model-routing]]: the general pattern of sending each kind of work to the cheapest model that can do it.
- [[claude-code]]: hooks, skills and plugins as the enforcement mechanism.
- [[portal-by-spotify]]: the product that hosts the worker modes.
- [[agent-harnesses]]: delegation and tool interception are harness-level controls.
- [[verifier-bottleneck]]: the missed thread-safety bug is a reminder that cheap workers need checking too.

## Follow-ups

- [ ] [shunt plugin source](https://github.com/sorantis/portal-ai-plugins/tree/add-shunt-claude/plugins/shunt): read the hook scripts; the pattern could be reused with a different worker backend.
- [ ] [spotify/portal-ai-plugins](https://github.com/spotify/portal-ai-plugins): the official plugin marketplace.
- [ ] [AiKA Modes docs](https://backstage.spotify.com/docs/portal/core-features-and-plugins/aika/modes): what a mode can do, and its runtime limits.
- [ ] [Gartner: AI coding costs to surpass developer salary by 2028](https://www.gartner.com/en/newsroom/press-releases/2026-06-24-gartner-predicts-ai-coding-costs-will-surpass-average-developer-salary-by-2028-as-token-consumption-surges): the cost forecast the article leans on.
