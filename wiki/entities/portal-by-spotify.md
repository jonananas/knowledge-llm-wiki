---
type: entity
tags: [product, developer-portal, ai-agents, developer-tools]
updated: 2026-12-07
---

# Portal by Spotify

Portal by Spotify is Spotify's commercial developer-portal product, sold through backstage.spotify.com. Its AI assistant, AiKA, supports **Modes**: declarative agents defined by instructions, a model, parameters and optional MCP tools. Modes run on an ephemeral runtime ("think AWS Lambda, but for agents") and can be called from the Portal CLI or API. A mode resolves from the user's own, then the team's, then a public one, and is limited to 30 s per invocation. [[portal-by-spotify-claude-code-token-usage]]

In the vault, Portal appears as the worker backend for [[model-routing]] from [[claude-code]].

## Related Pages

- [[model-routing]]
- [[claude-code]]
