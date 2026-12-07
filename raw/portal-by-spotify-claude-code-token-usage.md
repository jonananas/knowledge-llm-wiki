# Portal by Spotify cut my Claude Code token usage by 90%

Source URL: https://engineering.atspotify.com/2026/9/portal-by-spotify-cut-my-claude-code-token-usage-by-90
Author: Dimitri Mazmanov, Principal Product Manager (Spotify Engineering blog)
Published: 2026-09-03
Captured: 2026-12-07

## Premise

- "Most of what an AI coding agent does for me isn't thinking. It's I/O." Reading files and writing boilerplate consume most of the tokens.
- Cost context: a linked Gartner forecast says AI coding costs will pass the average developer salary by 2028. The author also says "a quarter of engineering leaders already burn $200–$500 per developer per month on tokens" (no source given).

## Approach: delegate I/O to a cheap worker model

- **Portal by Spotify** (commercial product, sold via backstage.spotify.com) hosts **AiKA Modes**: "a declarative agent that runs on an ephemeral runtime - think AWS Lambda, but for agents." A mode has instructions, a model, parameters (e.g. temperature), and optional MCP tools. Modes are callable from the Portal CLI or API, can be public or private, and resolve user → team → public (forking a public mode overrides it).
- "Two modes, zero code": two public YAML-defined modes, both `model: gemini-2.5-flash`, temperature 0.2:
  - `bulk-reader`: answers a question about a set of files; outputs "structured bullets only".
  - `code-writer`: generates code from a spec plus reference files; "Output only the code". Output can be written straight to disk without Claude seeing it.
- Claude Code (the expensive model) keeps reasoning and editing; reading large files and writing boilerplate go to the worker, and only the summary comes back.

## Routing: the "shunt" Claude Code plugin

An earlier CLAUDE.md-rules version was "advisory, not enforced", so routing moved into a plugin with three layers:

1. **Hooks** (PreToolUse): `check-file-size` blocks `Read` on files above a line threshold (default 350) and points Claude to the `/bulk-reader` skill; targeted reads with offset/limit pass through. `check-bash-read` catches `cat`/`head`/`tail`/`less`/`more` on large files; piped commands pass through.
2. **Scripts**: bash wrappers around the Portal CLI, `bulk-read` and `code-write`. They wrap files in XML tags, strip markdown fences, and report token usage on stderr.
   - `bulk-read --question "What does this service do?" --paths src/Service.java src/Handler.java`
   - `code-write --spec "Write tests for UserService" --reference tests/OrderTest.java --target tests/UserTest.java`
3. **Skills**: markdown skills telling Claude when and how to call the scripts.

Threshold config: `SHUNT_MIN_LINES` env var, e.g. `{"env": {"SHUNT_MIN_LINES": "500"}}` in `.claude/settings.json`.

## Benchmarks

- "Tested against a Java monorepo across four scenarios... Mean bulk-read savings were around a whopping 90%."
- Code-write savings are "harder to measure in tokens"; no figure is given.
- Not reported: per-scenario numbers, number of runs, how tokens were counted (input/output, cached/uncached), cost data, or quality metrics.

## What doesn't work (author's caveats)

- "You can't delegate editing": worker summaries lack reliable line numbers.
- "You can't delegate reasoning": the worker missed a subtle thread-safety bug that Claude then found. Debugging, architecture and safety-critical code stay with Claude.
- "Latency adds up": 10–30 s per delegation, with a 30 s cap per Portal invocation. Small reads stay below the threshold because the overhead outweighs the saving.

## Closing argument

Modes are reusable, shareable and composable, and they decouple the routing decision from the worker, turning model routing from "a systems engineering problem into a configuration problem."

## Try it

```
claude plugin marketplace add spotify/portal-ai-plugins
claude plugin install portal@portal
claude plugin install shunt@portal
/portal:setup
```

Requires a Portal instance with AiKA enabled.

## Links

- AiKA Modes docs: https://backstage.spotify.com/docs/portal/core-features-and-plugins/aika/modes
- Gartner press release (2026-06-24): https://www.gartner.com/en/newsroom/press-releases/2026-06-24-gartner-predicts-ai-coding-costs-will-surpass-average-developer-salary-by-2028-as-token-consumption-surges
- shunt plugin source (links to a branch in a personal fork): https://github.com/sorantis/portal-ai-plugins/tree/add-shunt-claude/plugins/shunt
- Plugin marketplace: https://github.com/spotify/portal-ai-plugins
- Try Portal: https://backstage.spotify.com/contact-us/try-portal
