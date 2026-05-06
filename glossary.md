# Glossary

Plain-English definitions for every term in this repo.

---

**MCP (Model Context Protocol)**
An open standard, originally published by Anthropic, that defines how AI applications talk to external tools and data sources. The "common plug" between AI apps and the rest of your software.

**Host**
The AI application — the thing with the chat window. Examples: Claude Desktop, Cursor, VS Code's AI panel, ChatGPT desktop. The host runs the LLM and decides when to use tools.

**Server (MCP server)**
A small program that exposes some capability — files, weather, your tickets, your inbox — through MCP. Servers can be local (a binary on your laptop) or remote (a service on the internet).

**Client (MCP client)**
A bookkeeping component *inside the host* that manages the conversation with exactly one server. If a host connects to three servers, it spawns three clients. You almost never deal with clients directly — but the term shows up in docs.

**Tool**
A *thing the AI can do* via a server: send a message, restart a router, create a calendar event. The AI sees a list of available tools and decides when to call one.

**Resource**
A *thing the AI can read* from a server: a file, a database row, a doc page. Resources are read-only context, not actions.

**Prompt** *(in MCP context)*
A pre-written prompt template a server offers. The user explicitly picks one (often through a slash-command menu in the host). Distinct from "the prompt you type" in everyday usage.

**Capability**
A feature category a server (or host) declares it supports during the handshake. Common capabilities: `tools`, `resources`, `prompts`, `sampling`. Not every server supports all of them.

**Transport**
*How* bytes move between host and server. MCP defines two: **stdio** (local subprocess, talking via standard input/output) and **Streamable HTTP** (over the network).

**stdio**
Short for *standard input/output*. The two basic streams every Unix process has for reading input and writing output. MCP servers launched as subprocesses use stdio to talk to their host.

**Streamable HTTP**
The HTTP-based MCP transport. Lets a remote server be reached over the internet and serve many hosts at once.

**JSON-RPC 2.0**
The message format MCP uses on top of whichever transport. Each message is a small JSON object that names a method (e.g. `tools/call`) and its arguments. You don't write these by hand — the SDK does.

**Handshake / initialize**
The opening exchange when a host connects to a server. Both sides report their version and capabilities. Until this completes, no real work happens.

**Sampling**
A reverse-direction feature where a server can ask the host to run an LLM call on its behalf. Used by servers that need a touch of AI reasoning to do their job. Most servers don't use it.

**LLM (Large Language Model)**
The AI model itself — Claude, GPT, etc. It lives inside the host and is the part that actually decides which tools to call. MCP doesn't *contain* an LLM; it's the plumbing the LLM uses.

**SDK (Software Development Kit)**
A package that handles the boring parts of speaking MCP so you can focus on your tool's logic. Official SDKs exist for TypeScript, Python, Go, Rust, Java/Kotlin, C#, Swift.

**Server registry**
A community-maintained catalog of public MCP servers. The official one lives at <https://github.com/modelcontextprotocol/servers>.
