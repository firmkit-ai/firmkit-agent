<img src="assets/logo-512.png" alt="Firmkit" width="80">

# Firmkit

The company MCP. Your AI starts and runs a company with you: Firmkit hosts the website and apps, your own domain, the company's email, Stripe payments, analytics and Git repos.

Server URL: `https://firmkit.cc/mcp` (streamable HTTP). You sign in with Google when you connect. No API key.

## Add Firmkit

**Claude** (web, desktop, mobile): Settings → Connectors → Add custom connector. Name `Firmkit`, URL `https://firmkit.cc/mcp`, then Connect.

**Claude Code**: add the server, then run `/mcp` in Claude Code to sign in.

```sh
claude mcp add --transport http firmkit https://firmkit.cc/mcp
```

Or install the plugin, which adds the server and the skills:

```
/plugin marketplace add firmkit-ai/firmkit-agent
/plugin install firmkit@firmkit
```

**Cursor**: add this to `~/.cursor/mcp.json`, then sign in from Settings → MCP.

```json
{ "mcpServers": { "firmkit": { "url": "https://firmkit.cc/mcp" } } }
```

**VS Code**:

```sh
code --add-mcp '{"name":"firmkit","type":"http","url":"https://firmkit.cc/mcp"}'
```

**Gemini CLI**: install the extension (the server and the skills), then `/mcp auth firmkit` to sign in.

```sh
gemini extensions install https://github.com/firmkit-ai/firmkit-agent
```

**ChatGPT**: turn on developer mode, go to [chatgpt.com/plugins](https://chatgpt.com/plugins), + → Add custom MCP server, paste the URL and choose OAuth.

**Codex**:

```sh
codex mcp add firmkit --url https://firmkit.cc/mcp
codex mcp login firmkit
```

**Other clients**: any client that supports remote MCP servers with OAuth. Use the URL above.

## Skills

```sh
npx skills add firmkit-ai/firmkit-agent
```

| Skill | Use it to |
|---|---|
| `start-my-business` | Go from an idea to a company with a live landing page, an email address and first customers |
| `launch` | Make an offer and take payments with Stripe, test mode first |
| `grow` | Run small weekly experiments to get customers, with tagged links and a growth log |
| `answer-email` | Draft replies to customer email for you to approve |
| `weekly-review` | See the last 7 days (visitors, sign-ups, revenue) and this week's next steps |
| `setup-routines` | Set up Claude scheduled tasks that run the company while you're away |

The Claude Code plugin and the Gemini CLI extension include these skills.

## In this repo

| Path | For |
|---|---|
| `.claude-plugin/` | Claude Code plugin and marketplace |
| `.cursor-plugin/`, `mcp.json` | Cursor plugin |
| `.grok-plugin/`, `.mcp.json` | Grok Build plugin (`.mcp.json` is also the Claude Code plugin's server) |
| `gemini-extension.json` | Gemini CLI extension |
| `server.json` | MCP Registry entry (`cc.firmkit/firmkit`) |
| `skills/` | The skills |

The plugins contain no code, hooks or scripts. They connect to one endpoint, `https://firmkit.cc/mcp`, which signs you in with OAuth.

## Links

[Website](https://firmkit.cc) · [Docs](https://firmkit.cc/docs) · [Pricing](https://firmkit.cc/pricing) · [Privacy](https://firmkit.cc/privacy) · [Terms](https://firmkit.cc/terms) · Support: [support@firmkit.cc](mailto:support@firmkit.cc)

MIT License.
