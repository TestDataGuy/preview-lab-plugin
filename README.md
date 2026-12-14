# Preview Lab for AI agents

[Preview Lab](https://getpreviewlab.com) designs link preview cards: the picture people see when a link is texted in iMessage, WhatsApp or Google Messages, or posted in Slack, Discord or X. It publishes each card as a short link, sends taps on to your page and counts them. It also makes two-act links: the card in the thread is the setup, and the page behind the tap is the punchline, with buttons your friend can play.

This repository is the Preview Lab plugin. It works in Claude Code, Codex, GitHub Copilot (VS Code, Copilot CLI and the Copilot app), Cursor, Gemini CLI and Antigravity CLI. It contains:

- **The Preview Lab MCP server** at `https://getpreviewlab.com/mcp` (Streamable HTTP).
- **`link-previews` skill:** design, publish and manage a card: colours, layout, badge, photo or a piece from the art library, motion, and what each app will show.
- **`make-surprise` skill:** the timing of a two-act link, with worked examples.

## What works without a key

With no key you get the drawing tools: `preview_card`, `try_looks`, `card_variants`, `list_art` (184 original, text-free backgrounds, scenes and objects), `upload_media` (your own images), `show_link` (any Preview Lab link drawn as its card), `promo_options`, `list_promos`, `study_brand`, `html_card_guide` and the two-act tools (`make_surprise`, `list_stages`, `show_surprise`, `play_surprise`, `receipt`, `reply_to`). Cards can be 1200×630, or portrait (1080×1350) and tall (1080×1920) for apps that keep a picture's shape. Their preview links show the card and count nothing.

Publishing tracked links, motion, uploads, link changes and stats need a Preview Lab key. Accounts aren't open to the public yet, so for now everyone gets the keyless tools, and the plugin asks for no key. When accounts open, keys will come from [getpreviewlab.com/app/keys](https://getpreviewlab.com/app/keys).

## Install

| Harness | Install | Your key |
|---|---|---|
| Claude Code | `claude plugin install preview-lab --marketplace TestDataGuy/preview-lab-plugin` | `claude mcp add --transport http preview-lab https://getpreviewlab.com/mcp --header "Authorization: Bearer KEY"` (replaces the plugin's keyless server) |
| Codex | `codex plugin marketplace add TestDataGuy/preview-lab-plugin`, then `codex plugin add preview-lab@preview-lab` | `codex mcp add preview-lab --url https://getpreviewlab.com/mcp --bearer-token-env-var YOUR_ENV_VAR` (replaces the plugin's keyless server), with your key in that variable |
| GitHub Copilot CLI | `copilot plugin install TestDataGuy/preview-lab-plugin` | `copilot mcp add --transport http --header "Authorization: Bearer KEY" preview-lab https://getpreviewlab.com/mcp` |
| VS Code | Open `vscode://chat-plugin/install?source=TestDataGuy%2Fpreview-lab-plugin&plugin=preview-lab` | Add `"headers": { "Authorization": "Bearer ${input:pl-key}" }` to the server in `mcp.json` |
| Cursor | Settings → Plugins → add from `https://github.com/TestDataGuy/preview-lab-plugin` | Add `"headers": { "Authorization": "Bearer YOUR_KEY" }` in `~/.cursor/mcp.json` |
| Gemini CLI | `gemini extensions install https://github.com/TestDataGuy/preview-lab-plugin` | Add `"headers": { "Authorization": "Bearer YOUR_KEY" }` to the server in the extension settings |
| Antigravity CLI | `agy plugin install https://github.com/TestDataGuy/preview-lab-plugin` | As for Gemini CLI |

### Just the server

Any MCP client can add the server on its own, without the skills:

```bash
claude mcp add --transport http preview-lab https://getpreviewlab.com/mcp
```

```bash
codex mcp add preview-lab --url https://getpreviewlab.com/mcp
```

For anything else (Windsurf/Devin, Cline, Zed, Warp, Kiro, Goose, agent frameworks):

```json
{
  "mcpServers": {
    "preview-lab": {
      "url": "https://getpreviewlab.com/mcp",
      "headers": { "Authorization": "Bearer <your pl_live_ key, or leave this header out>" }
    }
  }
}
```

One-click links for Cursor, VS Code, Kiro and Goose are on [getpreviewlab.com/agents](https://getpreviewlab.com/agents).

### claude.ai and ChatGPT

On claude.ai: Customize → Connectors → Add custom connector, URL `https://getpreviewlab.com/mcp`, no sign-in. The keyless tools work there. claude.ai and ChatGPT connectors sign in with OAuth, which Preview Lab doesn't offer yet, so they can't send a key.

## Try it

- "Make a link card for Forkful's supper club on Friday at 7, for texts and email." (Forkful and Kinetic are sample brands.)
- "Show me four looks for a 30% off card for Kinetic."
- "Pick a piece from the Preview Lab art library and make a spring lookbook card over it."
- "Make a two-act link that lets the group chat vote on dinner."

Without a key, your agent hands back a link that shows the card in any chat. Those links aren't counted. Counted links come from signing in at getpreviewlab.com.

## What's in this repository

| File | Read by |
|---|---|
| `plugin.json`, `mcp.json` | [Agent Plugins 1.0](https://agent-plugins.org): VS Code, Copilot CLI and app, Cursor, Codex |
| `.claude-plugin/plugin.json`, `.mcp.json`, `.claude-plugin/marketplace.json` | Claude Code |
| `gemini-extension.json` | Gemini CLI (Antigravity CLI imports it) |
| `server.json` | The [MCP Registry](https://registry.modelcontextprotocol.io) |
| `skills/*/SKILL.md` | Every harness ([Agent Skills](https://agentskills.io)) |

The portable `mcp.json` carries no key by design: the Agent Plugins format forbids secrets in headers. Each harness adds your key in its own settings, as in the table above.

## Privacy and support

- Privacy: https://getpreviewlab.com/privacy
- Terms: https://getpreviewlab.com/terms
- Issues: https://github.com/TestDataGuy/preview-lab-plugin/issues

The plugin files are MIT licensed. The Preview Lab service has its own terms.
