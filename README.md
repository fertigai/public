# fertig.ai Agent Skills

Agent Skills for driving a [fertig.ai](https://fertig.ai) workspace through its **MCP** (Model Context Protocol) server. Load them into an MCP-capable AI assistant alongside the workspace MCP connection, and the assistant gets grounded, accurate guidance for managing your workspace with the `fertigai_*` tools.

## What's here

One [Agent Skill](https://agentskills.io): `skills/fertigai-mcp`. Its `SKILL.md` is the index (endpoint, auth, ids, pagination, permissions, errors, the full `fertigai_*` tool catalogue, and what is not available over MCP yet), and detailed per-domain guides are bundled under `references/`:

| Reference | Covers |
|---|---|
| `agents.md` (+ `agents-workflow.md`) | Creating and configuring agents, branches, the conversation workflow graph, and setting groups |
| `attachments.md` | Attaching functions, system tools (transfer settings and transfer rules included), and knowledge bases to a branch or workflow node |
| `knowledge-base.md` | Knowledge base folders and file uploads (up to 5 MB), renaming, moving and deleting items, dynamic folders that a script keeps in sync on a schedule, crawl folders that sync a website's pages and PDFs, with previews, test runs, manual runs and a run history, and storage usage and the monthly crawl page quota |
| `functions.md` | Typed JavaScript functions: tools agents call, pre- and post-conversation functions, and general functions for mail hooks, task triggers and schedules |
| `scripting.md` | The shared JavaScript/TypeScript environment for every function type: `run(ctx)`, built-in primitives, limits |
| `integrations.md` | The integration catalogue and function presets, connections (credentials, write-only), remote MCP servers whose tools become functions, and installing integration sources |
| `tasks.md` | Tasks, task types, the field library, labels, and task triggers |
| `custom-objects.md` | Custom object types and records (fields, lookups, filters), contacts, finding and merging duplicate contacts |
| `mail-templates.md` | Reusable HTML email templates |
| `webhooks-and-mail-hooks.md` | Outbound webhooks (events, signature verification, test sends, delivery log and retries) and inbound mail hooks that run a function per received email |
| `secrets.md` | Workspace secrets (write-only): static values, and dynamic secrets whose value a script refreshes on a schedule, with test runs, manual runs and a run history |
| `conversations.md` | Reading and searching conversation history, flagging conversations, their workflow route and post-conversation function runs |
| `telephony.md` | Phone numbers and number blocks, routing them to agents or call flows, call flows, call queues, audio prompts, opening hours and holidays |
| `live-calls.md` | Live calls: seeing who is on a call and controlling it (hang up, hold, mute, add, remove, transfer), and the call action log |
| `sip-trunks.md` | Creating, replacing and deleting SIP trunks from a provider template or by hand, placing test calls, and checking whether a trunk is registered or reachable, and healthy |
| `analytics.md` | Conversation analytics, counter values and the agents, tasks and telephony dashboards (read-only) |
| `counters.md` | Counters: defining and archiving counts of business events that scripts and call-flow counter nodes increment, their increments per counter, conversation or call, and the call flows that use them |
| `workspace-admin.md` | Reading the workspace, members and pending invites, groups, roles and permissions, API key metadata, products and licenses, chat models, and billing plan and usage (read-only) |

## Connecting to the MCP

The workspace MCP endpoint is:

```
https://<your-org-host>/api/v1/workspaces/<workspace-slug>/mcp
```

Authenticate with a workspace API key (`wsk_...`, created in workspace settings under API keys), sent as an `Authorization: Bearer <wsk_...>` header. Transport is MCP Streamable HTTP. See `skills/fertigai-mcp/SKILL.md` for the shared conventions and the full `fertigai_*` tool catalogue.

## Using the skill

The MCP server ships this skill itself, so adding the endpoint is usually enough:

- Clients that support skills over MCP (for example Claude Code and VS Code) load it from the server as `fertigai-mcp`.
- In every other client the assistant reads it through the `fertigai_guide` tool, which returns `SKILL.md` or one reference by topic; the server's instructions tell it to.

To install it by hand instead (for example in an assistant without MCP):

1. Add the workspace MCP endpoint (URL + `wsk_` key) to your MCP client.
2. Make the skill available to the assistant: copy (or upload) the single `skills/fertigai-mcp` folder, including its `references/` directory, into your assistant's skills location.

The assistant reads `SKILL.md` first and pulls in a bundled reference file when a task calls for it.
