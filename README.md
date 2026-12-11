# OniPin — Gemini CLI / Antigravity extension

This folder is a self-contained Gemini CLI extension. It only declares the
remote OniPin MCP server; there is no local code to run.

```
extensions/gemini/
├── gemini-extension.json
├── GEMINI.md
└── README.md
```

## Install locally (test)

```bash
gemini extensions install ./extensions/gemini
# or link while developing
gemini extensions link ./extensions/gemini
```

Antigravity reads MCP servers from `~/.gemini/config/mcp_config.json` or
`.agents/mcp_config.json` in a workspace. Antigravity expects `serverUrl`:

```json
{
  "mcpServers": {
    "onipin": { "serverUrl": "https://onnivers.store/mcp" }
  }
}
```

## Publish to the gallery

The Gemini CLI extension gallery crawls public GitHub repositories. No PR or
email is needed:

1. Copy this folder to the **root** of a public repository, for example
   `onipin-gemini-extension` (the manifest must be at the repository root).
   If the repository name differs from `name` in `gemini-extension.json`
   (`onipin`), rename one of them so they match: Gemini CLI uses the manifest
   name as the extension id and expects it to match the install directory.
2. Add the GitHub topic **`gemini-cli-extension`** to the repository.
3. Create a tag/release whose version matches `version` in
   `gemini-extension.json` (for example `v0.2.15`).
4. Wait 24–48 h. The crawler indexes tagged repositories daily.
5. Verify indexing:

```bash
gh api 'search/code?q=repo:<owner>/<repo>+filename:gemini-extension.json' --jq .total_count
```

Install URL to share:

```bash
gemini extensions install https://github.com/<owner>/onipin-gemini-extension
```

Note: Google moved free/Pro/Ultra Gemini CLI users to Antigravity on 18 June
2026. Gemini CLI still works for Code Assist Standard/Enterprise and API-key
users, so the extension is mainly a developer and enterprise channel.
