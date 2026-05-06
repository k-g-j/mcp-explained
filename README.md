# mcp-explained

A friendly, jargon-light explainer for **MCP** (Model Context Protocol) — written for people who can install software and edit a config file, but don't necessarily write code for a living.

If you've heard "MCP" thrown around in conversations about Claude, ChatGPT, Cursor, or AI agents and want to actually understand what it is — start here.

---

## TL;DR

> **MCP is a standard way for AI apps to plug into the rest of the world.**
>
> Instead of every AI app inventing its own way to read your files, search your email, or check the weather, MCP gives all of them one common shape of "plug" — so any tool built once can work with any AI app that speaks MCP.

Think **USB-C, but for AI**. Or **app store, but the apps are little helpers your AI uses**.

---

## The 30-second analogy

Imagine your AI assistant is a **smart but isolated person sitting in a sealed room**. They can read and write, they're great at thinking — but they can't see your calendar, can't open your files, can't check the weather, can't send a Slack message.

To make them useful, you need to slide things under the door:

- 📅 "Here's today's calendar."
- 📁 "Here's the file you asked about."
- 🌦️ "Here's the weather in Boston."

**MCP is the standardized slot under the door.** It defines the *shape* of those exchanges so:

1. Anyone can build a new helper (a "server") that hands things through the slot.
2. Any AI app (a "host") can use any helper without custom integration.

Before MCP, every AI app + every external tool needed a custom one-off integration. After MCP, you build the helper once and it works in Claude Desktop, Cursor, VS Code, and anywhere else that speaks the protocol.

---

## The cast of characters

MCP has three roles. Once you know these three words, most MCP conversations make sense.

| Role | What it is | Example |
| ---- | ---------- | ------- |
| **Host** | The AI app you're using. The thing with the chat window. | Claude Desktop, Cursor, VS Code's AI panel |
| **Server** | A small program that exposes a *capability* — files, weather, your Linear tickets, your Gmail, etc. | "Filesystem MCP", "Linear MCP", "Weather MCP" |
| **Client** | The bit *inside the host* that talks to one server. The host spawns one client per server it connects to. | (Mostly invisible — you don't deal with these directly.) |

> **A host can connect to many servers at once.** That's the whole point. Your AI app can have a filesystem server, a calendar server, and a weather server all plugged in simultaneously, and pick the right one for whatever you ask.

```
┌─────────────────────────────────┐
│  HOST  (e.g. Claude Desktop)    │
│   ├── client ──── Filesystem MCP server
│   ├── client ──── Calendar MCP server
│   └── client ──── Weather MCP server
└─────────────────────────────────┘
```

---

## What does an MCP server actually expose?

Three flavors of thing. Don't worry about memorizing — most servers focus on **tools**.

### 🛠️ Tools — *"things the AI can do"*

Actions the AI can perform: send a message, create a calendar event, query a database, restart a router. These are usually what people mean when they say "MCP gave Claude the ability to do X."

> Example: a Linear MCP server might expose a `create_issue` tool. The AI can decide to call it when you say "file a bug for the login flow."

### 📂 Resources — *"things the AI can read"*

Read-only data the AI can pull in: a file's contents, a database row, a doc page. The AI uses these as **context** rather than as actions.

> Example: a Filesystem MCP server might expose your project files as resources. The AI can read them when answering "what does `auth.ts` do?"

### 💬 Prompts — *"pre-written templates the user can pick"*

Reusable prompt templates the server offers. The user (you) explicitly picks one, often via a slash-command menu in the host.

> Example: a code-review MCP server might offer a `/review-pr` prompt that pre-fills a thorough code-review request.

---

## A tiny end-to-end example

Imagine you've installed a "weather" MCP server in Claude Desktop. Here's what happens when you ask Claude *"What's the weather in Boston?"*:

1. **Claude (host) starts up** and reads its config file. It sees a weather server listed and launches it as a small background process.
2. **The weather server introduces itself**: "Hi, I'm `weather`, version 1.0. I expose one tool called `get_forecast` that takes a city name."
3. **You type your question.** Claude looks at the available tools, decides `get_forecast` is relevant, and calls it with `{ city: "Boston" }`.
4. **The server fetches the forecast** from the National Weather Service API, formats it, and returns it.
5. **Claude reads the result** and writes you a friendly answer.

You just used MCP. The "magic" is that *the same weather server would also work* in Cursor, in VS Code, on the command line — anywhere a host speaks MCP.

There's a runnable version of this in [`hello-mcp/`](./hello-mcp/) — about 30 lines of code.

---

## Why this matters (in plain terms)

- **For users:** more AI apps can do more useful things, with less per-app glue. You install a server once and it works wherever you want.
- **For builders:** you can publish an integration once and reach every MCP host in the ecosystem.
- **For everyone:** AI apps stop being walled gardens. The pieces are interchangeable.

---

## How do I actually use one?

Most hosts have a config file (often JSON) where you list MCP servers. For example, Claude Desktop reads from `~/Library/Application Support/Claude/claude_desktop_config.json`. A typical entry looks like:

```json
{
  "mcpServers": {
    "weather": {
      "command": "node",
      "args": ["/path/to/weather-server/index.js"]
    }
  }
}
```

Translation: *"When you start up, run this command. Talk to it through the standard input/output streams. That's my weather server."*

After saving the config and restarting the host, the server's tools become available to the AI.

> Different hosts have slightly different config locations and formats — but the *idea* (a list of servers, each with a command to launch) is universal.

---

## Read next

- 📖 [`how-it-works.md`](./how-it-works.md) — slightly deeper dive: transport, lifecycle, and what's actually flying over the wire.
- 📒 [`glossary.md`](./glossary.md) — quick definitions for every term in this README.
- 💻 [`hello-mcp/`](./hello-mcp/) — a minimal working MCP server you can run yourself.

---

## Official sources

- Spec & docs: <https://modelcontextprotocol.io>
- TypeScript SDK: <https://github.com/modelcontextprotocol/typescript-sdk>
- Python SDK: <https://github.com/modelcontextprotocol/python-sdk>
- Server registry: <https://github.com/modelcontextprotocol/servers>
