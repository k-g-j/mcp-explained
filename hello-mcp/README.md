# hello-mcp

The smallest possible working MCP server. About 30 lines of TypeScript.

It exposes one **tool** — `greet` — that takes a `name` and returns `"Hello, <name>!"`. The point is to see all the moving parts in one file.

---

## What you need

- **Node.js 20+** — check with `node --version`. If you don't have it, install from <https://nodejs.org> or via `brew install node`.
- That's it. No API keys, no accounts.

---

## Run it

From this directory:

```bash
npm install
npm run build
```

That compiles `src/index.ts` into `dist/index.js`. The compiled file is what your AI host will actually run.

You can sanity-check the server starts cleanly:

```bash
node dist/index.js
```

It will hang silently — that's correct. It's waiting on stdin for a host to talk to it. Press `Ctrl-C` to quit.

---

## Hook it into Claude Desktop

Open (or create) the config file:

```
~/Library/Application Support/Claude/claude_desktop_config.json
```

Add a `mcpServers` entry pointing at the compiled file. Replace the path with the actual full path to *your* `dist/index.js`:

```json
{
  "mcpServers": {
    "hello": {
      "command": "node",
      "args": ["/Users/YOU/code/mcp-explained/hello-mcp/dist/index.js"]
    }
  }
}
```

Save. **Fully quit and reopen Claude Desktop** (just closing the window isn't enough).

In a new chat, ask: *"Use the greet tool to say hi to Voidpaw."*

Claude should ask for permission to call the tool, then return `Hello, Voidpaw!`.

---

## Hook it into Claude Code

```bash
claude mcp add hello -- node /Users/YOU/code/mcp-explained/hello-mcp/dist/index.js
```

Then in Claude Code: *"Use the greet tool to say hi to Voidpaw."*

---

## What the code does, line by line

Open [`src/index.ts`](./src/index.ts). Annotated walkthrough:

1. **Imports** — `McpServer` is the class that handles the protocol. `StdioServerTransport` is the bit that reads/writes through standard input/output. `zod` defines the *shape* of allowed inputs.
2. **`new McpServer(...)`** — create the server and give it a name + version. The host sees these during the handshake.
3. **`server.registerTool(...)`** — declare a tool: its name, description, the input shape, and the function to run when called. The AI uses the description to decide whether the tool fits the user's request.
4. **`new StdioServerTransport()` + `server.connect(...)`** — wire the server up to stdin/stdout and start listening.

That's the whole thing. Real-world MCP servers add more tools, error handling, and maybe resources — but the skeleton is exactly this.
