---
name: fertigai-mcp
description: Use when managing a fertig.ai workspace through its MCP endpoint - creating or editing agents, branch attachments, knowledge base folders and files (including dynamic folders a script or a website crawl syncs on a schedule), prompt presets, functions of every type (tool, pre-conversation, post-conversation and general, including writing their JavaScript/TypeScript scripts) and scheduled function runs, tasks, task types, fields, labels and triggers, custom objects and their records, contacts, mail templates, webhooks, inbound mail hooks, or secrets (static, or dynamic ones a script refreshes on a schedule), reading and flagging conversations, connections, remote MCP servers, integration sources and function presets, routing calls (phone numbers, call flows, call queues, audio prompts, opening hours and holidays, SIP trunk setup, test calls and health), acting on live calls (hang up, hold and resume, mute and unmute, add or remove a participant, blind transfer) and reading their action log, reading workspace admin (members and pending invites, groups, roles and permissions, API key metadata, products and licenses, chat models, billing plan and usage), defining and archiving counters (event counts that scripts and call-flow counter nodes increment), or reading conversation analytics, counter values and the agents, tasks and telephony dashboards - via the fertigai_* tools. Detailed per-domain guides are bundled under references/.
---

# fertig.ai Workspace MCP (fertigai_*)

## Overview
The workspace MCP exposes your fertig.ai workspace configuration as MCP tools, all named `fertigai_*`. Point an MCP client at your workspace endpoint, authenticate with a workspace API key, and the tools let you manage agents and their configuration and attachments, the knowledge base, prompt presets, automation (functions of every type and scheduled function runs), tasks, task types, fields, labels and triggers, custom objects and contacts, mail templates, webhooks and inbound mail hooks, secrets, connections, remote MCP servers and integration sources, read and flag conversations, and route calls: phone numbers, call flows, call queues, audio prompts, opening hours, and SIP trunks with test calls and health, read the call log with each call's legs, transfers and conference participants, act on live calls (hang up, hold, mute, add, remove, transfer) with each call's action log, and read the workspace's members, groups, roles, API key metadata, licenses, chat models and billing, define counters that scripts and call flows increment, and report on conversation analytics, counter values and the agents, tasks and telephony dashboards. Every tool respects the API key's role permissions.

## Start with `fertigai_whoami`
Call `fertigai_whoami` FIRST, before any other tool, on every new connection. It takes no arguments and tells you how to call every other tool correctly:
```jsonc
{
  "principal": { "kind": "user", "name": "…", "email": "…" },   // or {"kind":"api_key"} for a wsk_ key
  "organization": { "slug": "acme", "name": "Acme" },
  "grant": "org_wide",                    // "org_wide" | "workspace"
  "scopes": ["mcp:read", "mcp:write"],
  "workspaces": [ { "slug": "support", "name": "Support", "role": "admin", "mcp_enabled": true }, … ],
  "toolsets": ["agents", "functions", …]  // the toolsets this connection exposes (see Toolsets)
  // "url_workspace_error": "…"           // only when the endpoint URL's workspace is not in workspaces
}
```
- **`grant: "workspace"`**: this connection is already scoped to one workspace. Every other tool call works as before; you do not need to pass `workspace`.
- **`url_workspace_error`** appears only when the workspace slug in the endpoint URL is not one of `workspaces[]`, because of a typo or because the user no longer has access to that workspace. Every workspace tool then fails with `404: workspace not found`, and passing `workspace` doesn't help. Stop and tell the user to correct the URL (the slugs that work are in `workspaces[]`) or, if the slug is right, that this connection can't reach the workspace.
- **`grant: "org_wide"`**: this connection can reach every workspace you're a member or manager of in the org. Every other `fertigai_*` workspace tool then REQUIRES a `workspace` argument: a slug taken from this response's `workspaces[]`. A call that omits it fails with an error telling you to pass one.
- **`workspaces`** lists only what this connection can reach: every workspace in the org for an org-wide grant, or the single bound workspace for a per-workspace grant (including a `wsk_` key).
- **`mcp_enabled`** on each workspace says whether MCP is enabled for it. Check it before you work in a workspace and skip every workspace where it is `false`: every tool call there except `fertigai_whoami` and `fertigai_guide` fails with a `403` saying MCP is not enabled for the workspace. Retrying won't help and no tool changes it, so tell the user that MCP is not enabled for that workspace.

Skipping `whoami` and guessing whether `workspace` is needed will fail on an org-wide connection and is never necessary: always call it first.

## Endpoint and auth
Two connection kinds, depending on whether you connect to one workspace or to every workspace you belong to in the org. Either way, transport is MCP Streamable HTTP.

- **Per-workspace** (the default):
  - URL: `https://<your-org-host>/api/v1/workspaces/<workspace-slug>/mcp`
  - Header: `Authorization: Bearer <wsk_...>` (a workspace API key; create one in workspace settings under API keys), or a per-workspace OAuth grant.
  - Every tool call is already scoped to `<workspace-slug>`; the optional `workspace` argument is ignored.
- **Org-wide** (opt-in):
  - URL: `https://<your-org-host>/api/v1/mcp` (no workspace slug in the path)
  - Header: an org-wide OAuth grant (connect once, reach every workspace you're a member or manager of in the org).
  - Every workspace tool call REQUIRES a `workspace` argument (a slug), since the connection has no single workspace to default to.

An OAuth connection that suddenly answers `401` after the user's password was reset or changed, after the user was deleted, or after the user revoked the client under Account > Connected apps, has ended its session: the OAuth tokens are revoked, so retrying won't help. A refresh that fails with `invalid_grant` means the same thing. The client must run the OAuth flow again and the user approves the consent screen again.

Call `fertigai_whoami` right after connecting to confirm which kind you have (its `grant` field), that the workspace slug in the URL is right (no `url_workspace_error`) and, on an org-wide connection, which workspace slugs you can target.

### Toolsets
Both URLs accept an optional `toolsets` query parameter that limits the tools the connection lists and can call, for clients that handle only a limited number of tools. Without it, every tool is available.

- Example: `https://<your-org-host>/api/v1/workspaces/<workspace-slug>/mcp?toolsets=agents,functions`
- Names (comma-separated): `agents` (agents, branches, attachments, pre-conversation functions, dynamic sections and test, post-conversation functions, system tools, knowledge base including uploads, edits, dynamic and crawl folders, prompt presets), `functions`, `integrations` (the catalogue and its test runs, function presets, connections, remote MCP servers and integration sources), `tasks`, `messaging` (mail templates, webhooks and mail hooks), `secrets`, `conversations`, `telephony` (phone numbers, call flows, call queues, audio prompts, schedules, SIP trunks and test calls, the call log, live call control), `objects` (custom objects and contacts), `admin` (read-only: the workspace, members and pending invites, groups, roles and permissions, API key metadata, products and licenses, chat models, billing plan and usage, fixed egress IPs), `analytics` (read-only: conversation analytics, counter values and the agents, tasks and telephony dashboards), `counters` (counters, their increments per counter, conversation or call, and the call flows that count on them).
- `actions` is a deprecated name for `functions` (actions became post-conversation functions); it still works, and `fertigai_whoami` reports it as `functions`. The tools that attach post-conversation functions to a branch are in `agents`.
- `fertigai_whoami` and `fertigai_guide` are always available; `fertigai_whoami` returns the active toolsets in `toolsets`.
- An unknown name fails the connection with an error that lists the valid names. Calling a tool outside the active toolsets fails with `tool <name> is not in the active toolsets (...)`.

## Tool catalogue by domain
| Domain | Tools (prefix `fertigai_`) | Reference |
|---|---|---|
| Identity and this guide (start here) | whoami, guide | this file |
| Agents + branches | agents_list/get/create/rename/delete/duplicate/copy_to_workspace/retry_sync, agent_branch_get/create/configure/update/close/reopen/delete, agent_set_active_branch, agent_branch_dynamic_sections_get/replace, agent_branch_pre_conversation_functions_get/replace, agent_branch_pre_conversation_test, agent_branch_post_conversation_functions_get/replace, agent_branch_versions_list/get/compare/restore/update/delete, prompt_presets_list/create/update/delete | references/agents.md (+ agents-workflow.md) |
| Branch attachments | agent_attachments_get, agent_branch_configure (shared with config), system_tools_list | references/attachments.md |
| Knowledge base (static, dynamic and crawl folders) | knowledge_base_list, knowledge_base_items_get/rename/move/delete, knowledge_base_folders_create, knowledge_base_files_create, knowledge_base_usage, knowledge_base_sync_get/update/test/run/runs/preview_content | references/knowledge-base.md |
| Functions | functions_list/get/create/update/delete/test, function_usages, function_keys_list/delete, function_executions_list/get, agent_function_executions_list, scheduled_functions_list/get/create/delete | references/functions.md |
| Integrations (catalogue: ready-made functions, attached by key) | integrations_list/get, integration_functions_test, integration_presets_list | references/integrations.md |
| Connections, remote MCP servers + integration sources | connections_catalogue/list/get/create/disconnect/reconnect/delete/setup_get/setup_action/mail_hook_regenerate, mcp_servers_list/get/create/update/delete/sync/functions, integration_sources_catalogue/list/install/uninstall/set_version | references/integrations.md |
| Script environment | (used by every function type) | references/scripting.md |
| Tasks | task_types_*, task_fields_*, task_labels_*, task_triggers_* (incl. test), task_views_*, tasks_list/get/create/update/comment/delete/events/subscribe/unsubscribe, tasks_relations_create/delete | references/tasks.md |
| Custom objects + contacts | custom_object_types_list/get/create/update/delete, custom_object_records_list/get/create/update/delete, contacts_list/get/create/update/delete, contacts_field_schema_get/update, contacts_duplicates, contacts_merge, contacts_tasks/conversations/calls | references/custom-objects.md |
| Mail templates | mail_templates_list/get/create/update/delete/preview | references/mail-templates.md |
| Webhooks + inbound mail hooks | webhooks_list/get/create/update/delete/test, webhook_deliveries_list/get, webhook_event_types_list, mail_hooks_list/get/create/update/delete, mail_hook_deliveries_list | references/webhooks-and-mail-hooks.md |
| Secrets (static and dynamic) | secrets_list/get/create/update/delete/run/test/runs | references/secrets.md |
| Conversations | conversations_list/get/flag/unflag/workflow/script_runs | references/conversations.md |
| Telephony routing | phone_numbers_list/create/update/delete/countries/prefixes, phone_number_blocks_list/create/update/delete, agent_phone_numbers_list, agent_branch_phone_numbers_list/attach/detach, call_flows_list/get/create/update/delete/phone_numbers/redirect_trunks, agent_call_flows_list, call_queues_list/get/create/update/delete, audios_list/get/upload/url/update/delete, schedules_list/get/create/update/delete, holidays_list, calls_list/get | references/telephony.md |
| Live calls (acting on calls going on now) | calls_control, calls_actions, calls_list (`live: true`), calls_get | references/live-calls.md |
| SIP trunks | sip_trunks_list/create/update/delete/predefined/config/health, sip_trunks_test_call_start/get/end | references/sip-trunks.md |
| Workspace admin (read-only) | workspace_get, members_list/get, groups_list, roles_list, permissions_list, api_keys_list/get, products_list, licenses_list, chat_models_list, billing_plan_get, billing_usage_get, egress_ips_get | references/workspace-admin.md |
| Analytics + dashboards (read-only) | analytics_get, dashboards_get | references/analytics.md |
| Counters | counters_list/get/create/update/archive, counter_increments_list, counter_usages, conversations_counters, calls_counters | references/counters.md |

Before using a domain's tools, READ its reference file (path relative to this skill) for field details, workflows, and gotchas. `references/scripting.md` covers the JavaScript/TypeScript environment shared by every function type (the `run(ctx)` contract, built-in primitives like `mail.send` and `llm.send`, sandbox limits). `fertigai_whoami` and `fertigai_guide` are workspace-agnostic (no `workspace` argument); every other tool listed here is workspace-scoped (see Conventions below). If a reference file is missing locally, call `fertigai_guide` with its name as `topic` (for example `{ "topic": "agents" }`; no topic returns this file), or fetch the latest from `https://raw.githubusercontent.com/fertigai/public/main/skills/fertigai-mcp/references/<name>.md` (this file: `https://raw.githubusercontent.com/fertigai/public/main/skills/fertigai-mcp/SKILL.md`).

## Not available over MCP
There are no tools for the following, so do not invent tool names or work around it; tell the user to use the portal.

### Portal-only by policy
These are never offered over MCP:
- importing contacts;
- exporting a contact's personal data;
- erasing a contact's personal data;
- the privacy audit;
- CSV exports.

### Portal-only
These stay in the portal:
- buying phone numbers;
- the managed service grant (the access a managing partner has to the workspace).

### Not available yet
These are managed in the portal for now:
- contact avatars;
- conversational agent tests;
- agentic workers and their skills;
- chats with agents: starting a chat and sending messages (web chat conversations can be read, see references/conversations.md);
- managing short links (functions can still create them, see references/scripting.md);
- the task notification inbox (subscribing to a task works, see references/tasks.md);
- the list of task tags and task counts (`fertigai_tasks_list` filters by tag, see references/tasks.md);
- custom object field statistics and record backlinks (the records that link to a record);
- the invoices list (the billing plan and usage can be read, see references/workspace-admin.md);
- the home dashboard (analytics and dashboards can be read, see references/analytics.md);
- streaming a call recording (`fertigai_conversations_get` returns a download link, see references/conversations.md);
- knowledge base uploads over 5 MB and file downloads;
- connections of OAuth types and remote MCP servers that sign in with OAuth (credential connections and MCP servers without auth or with a bearer token work);
- SIP trunk health tokens (the credential-free health URLs for uptime monitors);
- downloading a call's SIP capture (pcap);
- setting up or listing SIP devices, telephony groups and members' telephony settings (a phone number can ring a member or a telephony group by its id, see references/telephony.md);
- inviting, removing or changing workspace members, groups, roles, workspace settings or licenses (reading them works, see references/workspace-admin.md);
- creating, rotating or revoking API keys (their metadata can be read);
- changing the billing plan;
- creating or rotating function keys;
- revealing or rotating a webhook signing secret.

## Conventions shared by every tool
- **`workspace` targeting**: every tool except `fertigai_whoami` and `fertigai_guide` accepts an optional `workspace` argument (a workspace slug). On a per-workspace connection it's ignored, the connection is already scoped. On an org-wide connection it's REQUIRED: pass a slug from `fertigai_whoami`'s `workspaces[]`. Never guess a slug; use only a slug that `fertigai_whoami` (or a `list` tool) returned.
- **Public IDs** are prefixed and opaque: agents `agt_`, functions `fn_`, secrets `sec_`, mail templates `mtpl_`, webhooks `wh_` and their deliveries `whd_`, mail hooks `mhk_`, knowledge base items `kbi_` and their sync runs `ksr_`, tasks `tsk_`, custom object types `cot_` and records `cor_`, contacts `con_`, phone numbers `phn_`, call flows `cfl_`, phone calls `tc_`, counters `ctr_`, SIP trunks `st_`, connections `conn_`, MCP servers `mcp_`, integration sources `isrc_` and their versions `isrv_`, members `usr_` and pending invites `wsi_`, groups `grp_`, roles `role_`, API keys `wak_`, licenses `wpl_`, chat models `mdl_`, and similar. Always pass an id that a `list` or `get` returned; never invent one.
- **Pagination**: list tools accept `cursor` and `page_size` (1 to 100, default 20). Responses look like `{ "data": [...], "pagination": { "self": "<path>", "next": "<path|null>", "prev": "<path|null>", "has_more": bool } }`. `next` is the path of the next page, not a cursor, for example `/v1/workspaces/acme/agents?cursor=AAAAAAAAAAc&page_size=20`: to page, take the value of its `cursor` query parameter (here `AAAAAAAAAAc`) and pass that as `cursor`, with the same other arguments. Passing the whole `next` as `cursor` fails with `400: invalid cursor`. `next` is `null` on the last page. One list differs: `fertigai_contacts_duplicates` without `id` returns a bare `next_cursor`, which you pass as `cursor` unchanged (see references/custom-objects.md).
- **Permissions and licenses**: a role holds two kinds of permission, as in the portal's role editor. **User permissions** set a level per area: Agents, Tasks, Contacts and Agentic Workers are View or Edit, Conversations and Telephony are View, Chat is Use; Edit includes View. They are written here as Agents-View, Agents-Edit and so on. **Admin permissions** are on/off: Workspace settings, Members & roles, Billing, Integrations, Telephony setup, Call control, Data structure, Data export & privacy, and API keys & developer. `fertigai_permissions_list` returns the keys behind both. Agents, branches and their attachments, the knowledge base, functions and scheduled runs, mail templates, mail hooks, audio prompts and schedules need Agents-View to read and Agents-Edit to change. Creating a function, changing its code or type, any write that sets or changes `connection_bindings` or a secret parameter value (branch attachments, also when they change an attachment that holds them; usage fixes and task trigger `RunFunction` actions also when they only keep them), replacing a branch's pre- or post-conversation functions, a cross-workspace copy that creates functions or attaches pre- or post-conversation functions, scheduling a function run, and the function and pre-conversation tests also need Integrations; writing a post-conversation function or a branch's post-conversation list, or copying an agent or branch that has them, also needs Conversations-View. The integration catalogue and function presets need Agents-View; testing a catalogue entry needs Agents-Edit and Integrations. Remote MCP servers and webhooks need Agents-View to read and Integrations to change; connections, secrets and integration sources need Integrations for reads too; creating a dynamic secret, changing its script or schedule, and its run and test also need Agents-Edit. Creating a dynamic folder (a crawl folder too), changing its script, crawl options or schedule, and its sync run, test and content preview also need Integrations, and its script, crawl options, schedule and run history need Integrations to read. Phone numbers, call flows, call queues and SIP trunks need Telephony-View to read and Telephony setup to change (test calls too). Conversations, the call log, a call's action log and analytics need Conversations-View. Acting on a live call also needs Call control, or, without it, a call one of the member's own phones is on; an API key's role needs Call control. Counters, their increments and values need Conversations-View to read (their call-flow usages also Telephony-View) and Agents-Edit to create, change or archive. Tasks need the Tasks product (which includes Tasks-View); changes need Tasks-Edit. Contacts need the Tasks product and ... (line truncated to 2000 chars)
- **Errors**: a failed call returns `isError: true` and a message like `404: agent not found` or `422: <validation detail>`. Read the status and detail, fix the arguments, and retry. A `403` that says MCP is not enabled for the workspace is not a permission problem: MCP is off for that workspace (`mcp_enabled: false` in `fertigai_whoami`), so stop calling tools there and tell the user that MCP is not enabled for it. A `403` `feature not enabled` means the workspace lacks the product the tool belongs to (Chat or Tasks; `fertigai_products_list` shows them): retrying won't help, because features are enabled by your organization's managers, so tell the user to ask them. A `429` means the call was rate limited and nothing ran: the error names the seconds to wait (`Call again after N seconds.`), so wait that long, then call again. A `503` saying rate limiting is temporarily unavailable also means nothing ran: retry later.
- **Credentials are write-only**: SIP trunk passwords, connection fields and MCP server bearer tokens go in on create or update, and the tools that manage them never return them. A function's saved run history is not masked, though: a secret or connection credential that a script returns or logs can be read there (`fertigai_function_executions_get`).
- **Nested JSON fields** (agent config, function parameter schema, task type statuses, trigger conditions and actions, mail variables) are passed as JSON exactly as the matching `get` returns them. The safe pattern for any edit is: get, modify, send back.

## Typical flow
1. `fertigai_whoami` once per connection, to learn your grant type and (if org-wide) which workspace slugs you can target.
2. `list` or `get` to discover what exists and copy an id or a config object.
3. `create` or `update` with the required fields (see the domain's reference file).
4. For functions, `test` a draft before saving.
