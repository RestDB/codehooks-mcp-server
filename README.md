# Codehooks MCP

> [!IMPORTANT]
> The local MCP server in this repository is deprecated and no longer developed. Use the **Codehooks remote MCP** below instead: nothing to install, and you sign in with your Codehooks account instead of using an admin token.

With the Codehooks remote MCP, Claude, ChatGPT and other AI clients can build and run apps, APIs, automations and integrations for you on [Codehooks](https://codehooks.io). API routes, a database, queues, scheduled jobs and web hosting come with every project. The agent writes the code, deploys it to your project, sends test requests, reads the logs and works with your data. It works on apps that are already running too, so you can come back later and ask for changes.

The server URL:

```
https://mcp.codehooks.io/mcp
```

Full documentation: [codehooks.io/docs/remote-mcp](https://codehooks.io/docs/remote-mcp)

## Set it up

**Claude Code:** run this in a terminal, then start Claude Code, run `/mcp` and choose `codehooks` to sign in.

```bash
claude mcp add --transport http codehooks https://mcp.codehooks.io/mcp
```

**Claude Desktop and claude.ai:** open Settings → Connectors → Add custom connector, paste the server URL, then connect and sign in.

**ChatGPT** (desktop app on macOS): open Plugins in the sidebar (or Browse directory under Settings → Plugins), then Add → Add custom MCP server. Paste the server URL, choose OAuth and sign in.

**Other clients:** any client that supports remote MCP servers with OAuth sign-in should work with the same URL.

When you sign in, you choose what the client may do (Build, or Full access) and which projects it may reach (one project, or all of them). Then tell the agent which project and space to use, for example "Use the codehooks project mystore-ab12, space dev". The Connect page of each space in the [Codehooks admin](https://account.codehooks.io) shows that sentence with your project filled in.

You see and revoke the clients you have connected under [Agent connections](https://account.codehooks.io/account/connections).

## What the agent can do

| Area | What the agent can do |
| --- | --- |
| Code | Read, change, compile and deploy the source code of a space |
| Testing | Send requests to the deployed app and read its logs |
| Data | List collections, and query, add and update documents |
| Settings | See the names of environment variables, set them and ask you for secrets |
| Projects | List your projects and spaces, and create new ones with Full access |

In claude.ai, Claude Desktop and ChatGPT the agent has no shell, so pages are plain HTML, CSS and JavaScript (libraries come from a CDN), served next to your API. Images and fonts can't be uploaded from these clients (SVG can). In Claude Code the agent can also build a React or Vue app locally and deploy the whole folder.

## Scripts and CI: the HTTP API

For a job without a person in the chat, such as a deploy from GitHub Actions, use the HTTP API with a key. Create the key under [Agent connections](https://account.codehooks.io/account/connections) (New key), and choose what it may do, which project and space it reaches and when it expires.

```bash
curl -sS "https://mcp.codehooks.io/v1/projects/mystore-ab12/spaces/dev" \
  -H "Authorization: Bearer $CODEHOOKS_KEY"
```

Deploying a folder, GitHub Actions, logs, data and short-lived tokens: [codehooks.io/docs/http-api](https://codehooks.io/docs/http-api). OpenAPI: `https://mcp.codehooks.io/v1/openapi.json`.

## CLI, HTTP API or MCP?

| You are | Use |
| --- | --- |
| Developing on your own computer | The [CLI](https://codehooks.io/docs/cli) (`npm install -g codehooks`) |
| Deploying from CI, or calling Codehooks from another program | The [HTTP API](https://codehooks.io/docs/http-api) |
| Building in Claude or ChatGPT | The [remote MCP](https://codehooks.io/docs/remote-mcp) |

An AI agent that can run commands on your computer (Claude Code, Cursor and others) works well with the CLI too. See [AI agent setup](https://codehooks.io/docs/ai-agent-setup).

## If you used the local server

Remove it from your client's MCP configuration (the entry that runs the `ghcr.io/restdb/codehooks-mcp` Docker image, often through a `codehooks.sh` script) and add the remote one as above, so your agent doesn't mix up the two. Then, if nothing else uses it (a CI job, for example), remove the admin token you created for it with `coho remove-admintoken`.

A few things the local server did have no remote tool: dropping collections, indexes, schemas, capped collections, import and export, writing to or deleting from the key-value store, and file storage. Use the [Codehooks CLI](https://codehooks.io/docs/cli) for those.

## The Codehooks prompt

One file here is still maintained: [`src/chatgpt-prompt.md`](src/chatgpt-prompt.md), the Codehooks reference for AI agents. The remote MCP (`docs_get`) and `coho prompt` read it from this repository's `main` branch, so keep it at that path. Changes take effect within about 10 minutes of merging.

## Security researchers

We thank the following individuals for responsible disclosure and helping improve the security of this project:

- [Liran Tal](https://lirantal.com) – Reported a command injection vulnerability in the `query_collection` tool of the local server (May 2025)

To report a vulnerability, see [SECURITY.md](SECURITY.md).

## License

This project is licensed under the MIT License.
