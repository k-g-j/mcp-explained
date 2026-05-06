# How MCP actually works

A slightly deeper look, still kept light. Read [`README.md`](./README.md) first if you haven't.

---

## The big picture, slightly bigger

```
       ┌───────────── HOST (AI app) ─────────────┐
       │                                         │
       │   the LLM ◀──┐                          │
       │              │ (the AI decides which    │
       │              │  tool to call and when)  │
       │              │                          │
       │   ┌──────────┴──────────┐               │
       │   │   MCP CLIENT  #1   ─┼── stdio/HTTP ─┼──▶  MCP SERVER A  (e.g. filesystem)
       │   ├─────────────────────┤               │
       │   │   MCP CLIENT  #2   ─┼── stdio/HTTP ─┼──▶  MCP SERVER B  (e.g. calendar)
       │   ├─────────────────────┤               │
       │   │   MCP CLIENT  #3   ─┼── stdio/HTTP ─┼──▶  MCP SERVER C  (e.g. weather)
       │   └─────────────────────┘               │
       └─────────────────────────────────────────┘
```

One **host**, many **clients** (one per connected server), many **servers**. The clients are bookkeeping — they handle the conversation with one server each. The host is the brain coordinating it all.

---

## Transport: how messages move between host and server

"Transport" just means *how the bytes travel*. MCP supports two flavors:

### 🔌 stdio (standard input/output)

The host launches the server as a regular subprocess on your machine. They talk by writing lines to each other's input and output streams — the same mechanism that powers Unix pipes.

- Used by **local servers** (filesystem, local database, anything that runs on your laptop).
- Simple, fast, no network involved.
- The server only talks to *that one host* that launched it.

### 🌐 Streamable HTTP

The server runs as a web service somewhere (could be on your machine, could be on the internet). The host connects to it over HTTP and they exchange messages.

- Used by **remote servers** (a SaaS company offering an MCP endpoint, e.g. Sentry, Linear).
- Works across machines and across many hosts at once.
- Requires authentication if the server is non-public.

> **Both transports speak the same language on top.** The protocol on the wire is the same — only the delivery mechanism differs. So a server author writes the logic once and can offer it via either transport.

---

## What's actually on the wire?

MCP uses **JSON-RPC 2.0**, which is just a tidy convention for "send a JSON message, get a JSON message back." Every message looks roughly like:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "get_forecast",
    "arguments": { "city": "Boston" }
  }
}
```

You generally never write these by hand — the SDKs handle it. But it's reassuring to know "MCP" isn't a mysterious binary protocol. It's plain JSON over a stream.

---

## Lifecycle: what happens from launch to first tool call

1. **Initialize** — host launches the server, they exchange version info and feature flags ("I support tools and resources, what about you?"). This is the handshake.
2. **List capabilities** — host asks "what tools do you have?" and the server replies with names, descriptions, and the shape of inputs each one accepts.
3. **Hand the list to the LLM** — those tool descriptions are baked into the AI's context so it knows what's available.
4. **Use as needed** — when the AI decides to call a tool, the host forwards the call to the server, gets a result, and feeds it back to the AI.
5. **Shutdown** — when the host quits, it tells the server to clean up, then closes the connection.

---

## A few subtleties worth knowing

### Tools are *suggested* by the AI, not demanded

The AI looks at what's available and *decides* whether to call something. Most hosts ask you for permission before any tool actually runs (especially destructive ones). The server can also reject calls it doesn't like.

### Servers are dumb on purpose

A well-built MCP server is a thin wrapper around an existing API or system. It doesn't try to be smart — it exposes capabilities and lets the AI do the reasoning. This separation is what makes the ecosystem composable.

### Capabilities are negotiated

Not every server supports tools, resources, *and* prompts. During the handshake the server says what it offers, and the host adapts. A "tools-only" server is perfectly normal.

### Sampling: the reverse direction (advanced)

Sometimes a server needs the AI to think for it ("summarize this for me before I return it"). MCP has a feature called **sampling** that lets a server ask the host to run an LLM call on its behalf. Most servers don't use this, but it's why MCP is described as "stateful" and "bidirectional" rather than a one-way pipe.

---

## How this differs from "tool use" / "function calling"

If you've used the OpenAI or Anthropic APIs directly, you've seen *function calling* — the AI returns a structured "I want to call this function" message and your code runs the function.

**MCP is one layer up.** It's a standard for *where those functions come from*. Instead of every app hardcoding its own function library, MCP lets functions live in separate processes that any host can plug into. The AI still decides when to call; MCP decides where the catalog lives and how the host talks to it.

---

## Glossary check

If "stdio", "JSON-RPC", "transport", or "capabilities" are still fuzzy — pop over to [`glossary.md`](./glossary.md).

If you want to see all of this in code, the [`hello-mcp/`](./hello-mcp/) folder is a complete working server in about 30 lines.
