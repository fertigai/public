# Managing functions (fertigai_functions_*)

## Overview
A **function** is a reusable script (JavaScript) with a name, a description, a parameter schema, and a `script` (or a `visual_graph` or an `http_request`). Every function has one **type** that decides where it runs: an agent calls a `tool` function during a conversation, a `pre_conversation` function runs before a call or chat starts, a `post_conversation` function runs after the conversation, and a `general` function runs from mail hooks, task triggers, schedules, keys and other scripts (see Types below). Functions can optionally declare connection roles for external credentials.

Functions generated from a workspace's external MCP servers are listed with `source: "mcp"` (see MCP server functions below); ready-made integrations are a separate catalogue (integrations.md).

The script is an ES module with a `run(ctx)` export (TypeScript accepted), and the full built-in primitive set (`mail`, `llm`, `http`, `time`, `objects`, `secrets`, `functions.invoke`, `tasks`, ...), the runtime, and the sandbox limits are documented in the scripting reference (scripting.md). Shared MCP conventions (ids, pagination, errors, permissions) are in the skill index (SKILL.md). Every tool here also takes an optional `workspace` slug, required only when the connection is org-wide (see SKILL.md / `fertigai_whoami`).

## Tools
| Tool | Args |
|---|---|
| `fertigai_functions_list` | `search?`, `source?` (`custom` default, `mcp`, `all`), `type?`, `style?` (`script` or `visual`), `managed?`, `cursor?`, `page_size?` |
| `fertigai_functions_get` | `id` |
| `fertigai_functions_create` | `name`, `description`, `style`, `type`, `parameter_schema`, `script`, `connections?`, `visual_graph?`, `http_request?` |
| `fertigai_functions_update` | `id`, `name`, `description`, `type?`, `parameter_schema`, `script`, `connections?`, `visual_graph?`, `http_request?`, `usage_fixes?`, `dry_run?` |
| `fertigai_functions_delete` | `id` |
| `fertigai_functions_test` | `script?`, `parameter_schema?`, `ctx_params?`, `parameter_values?`, `function_id?`, `conversation_public_id?` or `script_ctx?` (post_conversation), `connection_bindings?`, `visual_graph?`, `http_request?` |
| `fertigai_function_usages` | `id` |
| `fertigai_function_keys_list` | `function_id`, `attached_function_id?` |
| `fertigai_function_keys_delete` | `function_id`, `key_id` |
| `fertigai_function_executions_list` | `function_id`, `cursor?`, `page_size?` |
| `fertigai_function_executions_get` | `function_id`, `execution_id` |
| `fertigai_agent_function_executions_list` | `agent_id`, `attached_function_id?`, `cursor?`, `page_size?` |
| `fertigai_scheduled_functions_list` | `status?`, `managed?`, `cursor?`, `page_size?` |
| `fertigai_scheduled_functions_get` | `id` |
| `fertigai_scheduled_functions_create` | `function_id`, `run_at`, `params?`, `repeat_every_seconds?`, `repeat_jitter_seconds?`, `connection_bindings?` |
| `fertigai_scheduled_functions_delete` | `id` |

## Fields
- `type`: `tool`, `pre_conversation`, `post_conversation` or `general` (see Types). Required on `create`; on `update` omit it to keep the type. Responses return it as a number: `1` tool, `2` pre_conversation, `3` post_conversation, `4` general; the server also accepts that number, so a read can be sent back as it is (the tool schema lists only the names).
- `style`: integer. `1` = Script (a JavaScript function, the common case), `2` = Visual (the drag-and-drop builder, which uses `visual_graph` instead of `script`), `3` = HTTP (one HTTP request; `http_request` instead of `script`, see HTTP functions below).
- `parameter_schema`: the arguments the agent must supply, `{ "parameters": [{ "key", "description", "type", "required" }] }`. `key` and `type` are required; `description` defaults to empty, `required` to `false`, and `properties` and `enum_values` to none. `key` is lowercase letters, digits and underscores, starting with a letter, max 32 characters. `type` is a name: `STRING`, `BOOLEAN`, `INTEGER`, `NUMBER`, `OBJECT` (nested `properties`, a list of parameters) or `ARRAY` (`item_schema`, one parameter). Responses return it as a number (`1` STRING to `6` ARRAY, in that order), and the number is accepted too, so a read can be sent back as it is. `enum_values` restricts a string or integer. Send `{ "parameters": [] }` when the function takes no arguments.
- `script`: the JavaScript module (see the return contract below).
- `connections`: the connection roles the script reads, `[{ "role", "slug", "required" }]`, at most 8. `role` is lowercase letters, digits and underscores, max 32 characters; `slug` is a connection type from the workspace's connection catalogue; a non-empty list must contain a required `default` role. The script reads `ctx.connections[role]`, and `ctx.connection` is the `default` role; it can also name a role in place of a connection id in calls to other functions and integration presets (scripting.md). Each place that runs the function binds a connection to each role through its `connection_bindings`, pre-conversation entries included (agents.md, Pre-conversation). Omit it or send `[]` when the function needs no connection. Responses return `connections` in the catalogue entry shape, with the `connected` candidates for each role (integrations.md).
- `style` is immutable, so `update` does not take it.

## Types
| `type` | Runs | Where you use it |
|---|---|---|
| `tool` | when an agent calls it during a conversation (branch or workflow node attachment), or from another script (`functions.invoke`, `functions.schedule`, the visual `call_function` node) | `fertigai_agent_branch_configure` (attachments.md) |
| `pre_conversation` | before an inbound call or a chat starts | `fertigai_agent_branch_pre_conversation_functions_replace` (agents.md) |
| `post_conversation` | once per conversation after post-call analysis, all of a branch's in parallel | `fertigai_agent_branch_post_conversation_functions_replace` (agents.md) |
| `general` | from a mail hook, a task trigger's `RunFunction`, a scheduled run, a standalone key, or another script (`functions.invoke`, `functions.schedule`, the visual `call_function` node) | `fertigai_mail_hooks_*` (webhooks-and-mail-hooks.md), task triggers (tasks.md), `fertigai_scheduled_functions_create` |

- A slot accepts only its type. Attaching a function of another type as a tool, to the pre- or post-conversation list, to a mail hook, a task trigger or a standalone key fails with `422: <fn_...> is a <type> function; this needs a <type> function`. Integration presets carry a type too (integrations.md).
- Pick the type when you create the function. `fertigai_functions_update { type }` changes it only while every use fits the new type; otherwise it fails with `422: the function has <n> use(s) that don't fit the new type`. `fertigai_function_usages { id }` lists the uses; move or detach the ones that don't fit first.
- Calls between scripts target `tool` or `general` functions. The callee gets `params` and only the connections the call binds in `options.connections` (scripting.md, Connections for a called function); a `tool` reached through `functions.invoke` inside an agent's run also gets that run's `conversation_id` and `agent_id`. A call to a `pre_conversation` or `post_conversation` function is refused: `functions.invoke` and `functions.schedule` throw an error with `error.code` `"wrong_function_type"`. Saving a visual graph whose `call_function` node targets one fails too. Put shared logic in a tool or general function that thin typed functions call.

### Visual call_function node
In a `visual_graph` (style `2`), a `call_function` node calls another `tool` or `general` function. Its `data` (here the function declares a role `crm` in its `connections`, of the same type as the target's `default` role):
```
{
  "target_function_id": "fn_...",
  "target_function_name": "crm_lookup",
  "params": "{ phone: ctx.params.phone }",
  "output_name": "result",
  "connection_bindings": [{ "role": "default", "value": "crm" }]
}
```
- `target_function_name` is the target's `key`, `params` a JavaScript expression (default `{}`), and `output_name` the variable that holds the call's `{ status, data }`: the outer `status` says whether the call ran, and the target's own `{ status, data }` is in `data` (scripting.md, Other functions).
- `connection_bindings` (optional) gives the target its connections: one `{ role, value }` per role the target declares. `value` is one of the roles this function declares in the same request's `connections`, or a connection id (`conn_...`). Leave a role out to leave it unbound. Anything other than a list of `{ role, value }` strings (role names, or a `conn_` id as the value) is a `422` naming the node.
- The node compiles to `functions.invoke('<key>', <params>, { connections: { <role>: '<value>' } })`, so the scripting rules apply at run time (scripting.md, Connections for a called function). A `conn_` value counts only when a member with the Integrations admin permission saves the function.
- `create` and `update` check every node whose `target_function_name` is a function key of the workspace against the target's declared roles, and refuse the save with `422: <code>: the call_function node's connection bindings don't fit the called function (node_id: <node id>, role: <target role>)`, naming the node and the target role:

| Code | Meaning |
| - | - |
| `connection_not_allowed:<role>` | The target declares no such role. |
| `caller_role_unknown:<value>` | The value is neither a role this function declares nor a `conn_` id. |
| `connection_not_found:<id>` | No connection of the workspace has this id. |
| `connection_type_mismatch:<got>:<want>` | The role or connection is of another type than the target role. |
| `connection_required:<role>` | A required role of the target is left unbound. |

- A disconnected connection does not block the save; the call fails at run time with `connection_disconnected` until it is reconnected.

## `ctx` and return value per type
Every type gets `ctx.params` (the arguments, matching `parameter_schema`), `ctx.event` (what triggered the run, see scripting.md) and, when roles are declared, `ctx.connection` (the `default` role's credentials) and `ctx.connections[role]`. On top of that:
- **`tool`**: `conversation_id` and `agent_id` when an agent calls it mid-conversation; `event.type` is `agent-invocation`. No transcript or conversation history.
- **`pre_conversation`**: the conversation about to start (channel, direction, call or conversation id, caller and called number, variables); `event.type` is `pre-conversation`. agents.md (Pre-conversation) lists what its `data` can set.
- **`post_conversation`**: the finished conversation; `event.type` is `post-call-analysis`:
  ```
  { conversation: { id, duration_ms, started_at, ended_at, caller: { number, called_number }, agent: { id, name },
                  call_outcome, ended_by },   // call_outcome and ended_by: a string or null
    transcript: [ { role: "agent"|"user", content, time_in_call_secs, sort_order, tool_calls: [...] } ],
    summary: "...", classification: { "<category_key>": "<value>" }, variables: { "<key>": "<value>" },
    workspace: { id, slug }, params, event, connection?, connections? }
  ```
  `conversation.normalize(ctx)` (scripting.md) renders the transcript into readable lines.
- **`general`**: `ctx.event.type` says which trigger ran it, and each trigger adds its payload: `mailhook` adds `ctx.mail` (the inbound message), `task-trigger` adds `ctx.task`: `{ id, key, number, type_id, title, status_id, status_category, priority, source, tags, label_ids }` (plus `ctx.ticket`, a legacy view of the same task for scripts written for ticket triggers: `priority` reads `"normal"` for `NONE` and `MEDIUM`, the source is `channel`; new scripts read `ctx.task`), and `function-call` carries the calling chain in `ctx.event`.

Every type returns the same envelope, `{ status: <integer 100-599>, data: <any JSON> }`; only what happens to `data` differs:
| `type` | `data` | A non-2xx `status` |
|---|---|---|
| `tool` | goes to the model as the tool result; response assignments apply (attachments.md) | the agent sees the error |
| `pre_conversation` | the pre-conversation output (agents.md) | the function is skipped |
| `post_conversation` | kept in the run history; nothing reads it | the run shows as failed |
| `general` | returned to an `invoke` or key caller | a key caller gets it as the HTTP status; an `invoke` caller finds it in `data.status`, under an outer `200`; a mail hook, task trigger or scheduled run shows as failed |

For `tool` and `pre_conversation` any other shape fails as `502 function-invalid-return-shape`, and so does a `general` function called with a key. For `post_conversation`, and for a run started by a mail hook, a task trigger or a schedule, any return value counts as a success, except `{ status, data }` with a non-2xx status, which fails the run. A thrown error surfaces as `500`, a timeout as `504`.

## HTTP functions
A style `3` function is one HTTP request, described by `http_request` (send it on `create`, `update` and `test`, and send no `script`). Enums are integers:
```
{ "method": 2,                                   // 1 GET, 2 POST, 3 PUT, 4 PATCH, 5 DELETE
  "url": "https://{{connection.subdomain}}.zendesk.com/api/v2/tickets",
  "query":   [ { "key": "async", "value": "{{params.async}}" } ],
  "headers": [ { "key": "accept", "value": "application/json" } ],
  "auth": { "kind": 3, "username": "{{connection.email}}/token", "password": "{{connection.api_token}}" },
  "body": { "kind": 2, "content": "{ \"ticket\": { \"subject\": \"{{params.subject}}\", \"priority\": \"{{params.priority}}\" } }" },
  "version": 1 }
```
- `auth.kind`: `1` None, `2` Bearer (`token`), `3` Basic (`username`, `password`), `4` API key (`api_key_name`, `api_key_value`, `api_key_placement`: `1` header, `2` query).
- `body.kind`: `1` None, `2` JSON, `3` Text. GET and DELETE take no body (kind `1`). JSON and Text set `content-type` unless a header row already does.
- Query and header keys are literal and unique (headers case-insensitive). `method`, `auth.kind` and `body.kind` are required, `version` is `1`, `url` is non-empty without `#`, header names are HTTP tokens, the fields of the chosen auth kind are non-empty, and a key auth already sets (`Authorization`, the API-key name) may not appear as a row.

Every `url`, query and header value, auth value and body `content` is a template: literal text with `{{ path }}` placeholders.
| Placeholder | Resolves to |
|---|---|
| `{{params.<key>}}` | a parameter value (`ctx.params`) |
| `{{connection.<field>}}` | a field of the `default` connection role |
| `{{connections.<role>.<field>}}` | a field of a named connection role |
| `{{secrets.<NAME>}}` | a workspace secret |

A `post_conversation` function can also template the conversation:
| Placeholder | Resolves to |
|---|---|
| `{{conversation.<field>}}` | a conversation field, e.g. `conversation.caller.number` |
| `{{summary}}` | the call summary (takes no field) |
| `{{transcript}}` | the transcript as readable lines (takes no field) |
| `{{variables.<key>}}` | a conversation variable |
| `{{classification.<key>}}` | a classification value |
| `{{workspace.<field>}}` | `workspace.id` or `workspace.slug` |

Spaces inside the braces are allowed (`{{ params.x }}`); segments are `[A-Za-z_][A-Za-z0-9_]*`, `params.*` may nest (`params.a.b`), `connection.*` and `secrets.*` take exactly one field, `connections.*` takes role and field. An unknown root, a missing field or an unclosed `{{` fails with the field path.

Encoding: placeholders in the URL and in query values are URL-encoded, except a `connection.*`, `connections.*` or `secrets.*` placeholder that starts the URL (a base URL such as `{{connection.base_url}}/tickets`), which is inserted as-is (any other placeholder there is rejected at save with an error on `url`); header, auth and text-body values are inserted as text (objects as JSON). A query row whose value resolves to the empty string is left out, so optional parameters stay optional. In a JSON body every placeholder must sit inside a JSON string; a string that is exactly one placeholder passes the value through with its type (numbers, booleans, objects, and an unset value drops the key), while mixed text is stringified. Placeholders are not allowed in JSON keys.

Result: `{ status, data }` with the upstream status and the response body, parsed as JSON when it is JSON, else the raw text. A network failure returns `{ status: 502, data: { error } }`. An invalid definition fails `create`/`update` with 422 `validation-error` and `test` with 422 `http-request-invalid`, detail `http_request invalid: <field>: <message>` (fields like `url`, `headers[0].key`, `body.content`). A missing `http_request` on a style-3 function fails as `invalid-function-body`. Responses for HTTP rows return an empty `script`; read `http_request` instead.

## MCP server functions
Remote MCP servers are added and synced with the `fertigai_mcp_servers_*` tools (integrations.md). Each tool a connected server offers appears as a function: `fertigai_functions_list` returns them with `source: "mcp"` (or `"all"`), and they read back with `is_preset_link: true`. They mirror the server's tools and stay in sync with it: a changed tool updates its function, and a tool the server no longer offers removes its function.

- They are read-only. `fertigai_functions_update` is rejected with `422` (`preset_link_locked: function is managed by its MCP server and cannot be edited`), and `fertigai_functions_delete` with `409` (`mcp_generated_locked: MCP tool functions cannot be deleted`).
- Attach one like any function, by its `fn_...` id (attachments.md). Its `parameter_values` are set for you: every parameter is filled by the model, described by the tool's own parameter description, and values you send are replaced.

## Functions a connection keeps
Some connection types come with their own functions, linked to a built-in function preset. The workspace keeps them for the connection while it exists.
- They carry `managed_by`: `{ "kind": "connection", "id": "conn_...", "key": "..." }`, naming the connection and the connection type's own key for the function. It is `null` or absent on every other function.
- `fertigai_functions_list` hides them by default (`managed` omitted or `false`); `managed: true` lists only them, whatever `source` says. `fertigai_functions_get` reads one by id.
- They are read-only: `fertigai_functions_update` and `fertigai_functions_delete` answer `409` (`managed-by-connection`: the function changes and goes away only with the connection). A mail hook can't run one either (409); the connection's own mail hooks do (webhooks-and-mail-hooks.md).
- They go away when the connection is deleted (`fertigai_connections_delete`).

## Optional parameters
When a function is called, an optional parameter (`required: false`) may be omitted or sent as `null`; both count as not supplied, and `null` reaches the script unchanged. A required parameter sent as `null` is rejected as missing.

## Test before you save
`fertigai_functions_test` runs a draft (without saving) and returns the outcome and logs. To try a ready-made catalogue entry as it is, use `fertigai_integration_functions_test` instead (integrations.md, Testing an entry). Always test a new or changed `script` (or `visual_graph`, `http_request`) before `create` or `update`. `script` is optional when `http_request` is set.

- `ctx_params`: the arguments, keyed by parameter key, as the model would send them in a call. The script reads them as `ctx.params`; with a `parameter_schema`, keys the schema doesn't declare are dropped.
- `parameter_schema`: the schema you will save, in the same form as for `create`. With it, `ctx_params` is checked as in a real call: a missing required argument, a wrong type or a value outside `enum_values` is a `422` naming the parameter. Omit it to run without checks.
- `parameter_values` (optional): a source per parameter as on an agent attachment, in the four-source shape (attachments.md), to test a `Static`, `Secret` or `DynamicVariable` value. Every parameter you leave out is filled by the model, from `ctx_params`. A source you send has the attachment shape, `description_override` included.

```
fertigai_functions_test {
  "script": "export async function run(ctx) {\n  return { status: 200, data: { id: ctx.params.customer_id, team: ctx.params.team } }\n}",
  "parameter_schema": { "parameters": [
    { "key": "customer_id", "description": "The customer's id", "type": "STRING", "required": true },
    { "key": "team", "description": "The team", "type": "STRING", "enum_values": ["sales", "support"] }
  ] },
  "ctx_params": { "customer_id": "C-1042" },
  "parameter_values": { "team": { "source": { "Static": { "value": "sales" } } } }
}
```

To test a `post_conversation` function with the `ctx` a real run gets (see `ctx` and return value per type), pass exactly one context source: `conversation_public_id` (a past conversation, its transcript, caller and variables) or `script_ctx` (a mock in the same shape: `{ conversation: { id, duration_ms, started_at, ended_at?, caller: { number?, called_number? }, agent: { id, name }, call_outcome?, ended_by? }, transcript: [{ role, content, time_in_call_secs?, sort_order?, tool_calls? }], summary?, classification?, variables? }`). Both, or an unknown field in `script_ctx`, is rejected. An `http_request` draft then accepts the conversation placeholders. A result without the `{ status, data }` envelope still succeeds. Without a context source the run gets the plain test `ctx` (`event.type` `manual-test`).

## Stale usages
An update may not break the places that use the function: agent and workflow attachments, task triggers that run it, and pending scheduled runs. `fertigai_function_usages { id }` lists every usage before you change anything: agent attachments, task trigger actions, scheduled runs and mail hooks, stale ones first, each with `is_stale`, `stale_reason` (set only when stale) and its `current_values`. It needs Agents-View. If the new parameters or connection roles would leave any of them stale, nothing is saved and the tool returns a `409` error with one line per usage: why it no longer fits, and its `current_values`.

- A usage whose only problem is a dynamic variable that its agent branch no longer declares does not block the update; declare the variable on the branch again or pick another source.
- Mail hooks have no parameter values, so they are never stale.
- Send the same update again with `usage_fixes`, one entry per listed usage. The update and every fix are saved together, or nothing is.
- `id` is the usage's id. `parameter_values` are its full new values, in the shape of its `current_values` (omit to keep them). `connection_bindings` replaces its role bindings, `[{ "role", "connection_public_id" }]` (omit to keep them).
- An agent or workflow attachment (`afn_...`) takes `parameter_values` in the four-source shape (attachments.md).
- A task trigger (`trg_...`) also needs its `action_index`, and its values are the trigger's inputs, which may use task placeholders such as `{{title}}` or `{{custom.<field>}}` (tasks.md). Without access to the Tasks product, the trigger is listed with only its id, index and reason. Fixing it also needs Tasks-Edit: with the product but without Tasks-Edit you see its name and values, but its fix fails with `403`.
- A scheduled run (`sfn_...`) can only be cancelled: `{ "id": "sfn_...", "cancel": true }`.
- A fix for an id that is not a usage of this function fails with `422`.
- `dry_run: true` runs the same checks and fixes without saving anything: the answer is what a real update would answer.

```
fertigai_functions_update {
  "id": "fn_...", "name": "Customer Lookup", "description": "Find a customer by id.",
  "parameter_schema": { "parameters": [{ "key": "customer_id", "description": "The customer's id", "type": "STRING", "required": true }] },
  "script": "export async function run(ctx) {\n  return { status: 200, data: { id: ctx.params.customer_id } }\n}",
  "usage_fixes": [
    { "id": "afn_...", "parameter_values": { "customer_id": { "source": { "Llm": { "description_override": "The customer's id" } } } } },
    { "id": "trg_...", "action_index": 0, "parameter_values": { "customer_id": "{{custom.customer_id}}" } },
    { "id": "sfn_...", "cancel": true }
  ]
}
```

## Function keys
A function key authenticates calls to a function. Every attachment gets its own key automatically; standalone keys are created and rotated in the portal. Over MCP you can only list and revoke keys, and no tool ever returns a key's value.
- `fertigai_function_keys_list` returns every key of the function, revoked ones included: `id`, `label`, `last_four`, `attached_function_id` (empty for a standalone key), `connection_bindings`, `created_at`, `last_used_at` and `revoked_at` (empty while the key works). Pass `attached_function_id` (`afn_...`) to see only the key of one attachment.
- `fertigai_function_keys_delete` revokes a standalone key at once; it stays in the list with `revoked_at` set. A key that belongs to an attachment cannot be revoked (`409`): detach the function instead. Revoking a key twice gives `404`. Needs Agents-Edit.

## Run history
- `fertigai_function_executions_list` lists a function's runs, newest first: status, duration, what triggered the run, and the attachment and key used.
- `fertigai_agent_function_executions_list` lists the function runs of one agent, optionally only those of one attachment (`attached_function_id`).
- `fertigai_function_executions_get` returns one run in full: the parameters it got, the return value (or a note that it was too large to keep), logs, the error and the triggering event (`trigger_event`; for a run another script started with connections, its `connections` lists `[{ role, connection_id }]`). It needs Agents-Edit; the two list tools need Agents-View.

## Scheduled runs
A scheduled run calls a function at a set time with fixed parameters: once, or on repeat.
```
fertigai_scheduled_functions_create {
  "function_id": "fn_...",
  "run_at": "2026-11-02T09:00:00Z",
  "params": { "customer_id": "C-1042" }
}
```
- `run_at` is an RFC 3339 timestamp and must be in the future; `params` is keyed by parameter key and must fit the function's `parameter_schema` (omit it, or send `{}`, when the function takes none). Either failing is a `422`; a function that is not in the workspace is a `404`.
- `repeat_every_seconds` (a whole number, at least 300) makes it recurring: when a run ends, the next one is created at the next multiple of the interval after `run_at` that is still in the future, with the same `params` and `connection_bindings`. Without it the function runs once. A workspace holds at most 50 recurring series; another one is a `422`.
- `repeat_jitter_seconds` (0 up to `repeat_every_seconds`; 0 or omitted means none) spreads a recurring series out: each next run lands at a random point up to that many seconds after the interval, counted from the previous `run_at` or from now when that is already past, so it leaves the fixed grid and never runs in the past. With `repeat_every_seconds: 420` and `repeat_jitter_seconds: 180` the runs come 7 to 10 minutes apart. Sending it without `repeat_every_seconds`, or above it, is a `422`.
- `connection_bindings` gives the run its connections, one per connection role the function declares: `[{ "role": "default", "connection_public_id": "conn_..." }]`. Once you bind any role, bind every required one. Each connection must be of the role's type and connected (`422` otherwise). Omit it to run without connections. Every run of a recurring series uses the same bindings.
```
fertigai_scheduled_functions_create {
  "function_id": "fn_...",
  "run_at": "2026-11-02T09:00:00Z",
  "repeat_every_seconds": 3600,
  "connection_bindings": [{ "role": "default", "connection_public_id": "conn_..." }]
}
```
- `fertigai_scheduled_functions_list` returns runs with the latest `run_at` first: function, `params`, `run_at`, `repeat_every_seconds` (recurring runs only), `repeat_jitter_seconds` (0 for none), `connection_bindings`, `status`, error, `managed_by` and `preset_key` (see Runs a connection keeps below). `fertigai_scheduled_functions_get` returns one run with the same fields. Runs a script scheduled with `functions.schedule` show the connections the script bound in `connection_bindings` too. Filter with `status`: `pending`, `running`, `succeeded` or `failed` (any other value is a `400`), and with `managed`: runs a connection keeps are hidden by default (omitted or `false`), and `true` lists only them. To see every run, list once without `managed` and once with `managed: true`.
- There is no update. To change a run, delete it and create it again.
- `fertigai_scheduled_functions_delete` cancels a pending run or removes a finished one for good. Deleting the pending run of a recurring series stops the series. A series also stops on its own when a bound connection is deleted. A run that is running right now gives `409`; wait for it to finish, then delete the next pending run. Finished runs are also cleaned up automatically after a while.
- A run a connection keeps can't be deleted: see below.
- Only a `general` function can be scheduled; another type fails with `422: function <fn_...> is a <type> function; only general functions can be scheduled`.
- Creating needs Agents-Edit and Integrations; deleting needs Agents-Edit.

### Runs a connection keeps
Some connection types come with their own recurring runs of a built-in function preset. While such a connection is connected, the workspace keeps those recurring series for it. Their runs are hidden from `fertigai_scheduled_functions_list` by default; pass `managed: true` to list them:
- `managed_by` is `{ "kind": "connection", "id": "conn_..." }`, naming the connection that keeps the run. It is `null` or absent on runs you scheduled yourself.
- `preset_key` is the key of the built-in function preset the run calls; `function_public_id` is empty and `function_name` is the preset's name. `preset_key` is empty on your own runs.
- The run uses the connection itself as its binding, and its interval and jitter come with the connection type.
- These series don't count toward the 50 recurring series of the workspace.
- They are read-only: `fertigai_scheduled_functions_delete` answers `409: the scheduled function is managed by its connection; it changes and goes away only with the connection`. To stop them, disconnect the connection (`fertigai_connections_disconnect`): the series ends shortly after (its pending run is removed; one running right now finishes without a next run), and a new series starts when it is connected again. Deleting the connection (`fertigai_connections_delete`) removes all of its runs, finished ones included.

## Example
```
fertigai_functions_create {
  "name": "Coin Flip", "description": "Flip a coin and return heads or tails.",
  "style": 1, "type": "tool", "parameter_schema": { "parameters": [] },
  "script": "export async function run(ctx) {\n  const result = Math.random() < 0.5 ? 'heads' : 'tails'\n  return { status: 200, data: { result } }\n}"
}
fertigai_functions_create {
  "name": "Order Status", "description": "Look up an order's status by its number.",
  "style": 3, "type": "tool",
  "parameter_schema": { "parameters": [{ "key": "order_number", "description": "The order number", "type": "STRING", "required": true }] },
  "http_request": { "method": 1, "url": "https://shop.example.com/api/orders/{{params.order_number}}",
    "query": [], "headers": [], "auth": { "kind": 2, "token": "{{secrets.SHOP_API_TOKEN}}" },
    "body": { "kind": 1, "content": "" }, "version": 1 }
}
```

## Common mistakes
- Looking for a connection's own functions, mail hooks or secrets in a list without `managed: true`: they are hidden by default.
- Returning a bare value instead of `{ status, data }`: fails as `502` for a `tool` or `pre_conversation` function, and for a `general` function called with a key. Always return the two-field object.
- Forgetting to `await` an outbound primitive (mail, http, ...): the run fails with a "missing await" error.
- Declaring `connections` without a required `default` role: rejected.
- Passing `style` to `update`: it is immutable; omit it.
- An unquoted placeholder in a JSON body (`"n": {{params.n}}`): rejected with `422`. Quote it (`"n": "{{params.n}}"`); a whole-string placeholder keeps the value's type.
- Sending `script` together with `http_request`: the script is ignored; send only `http_request`.
- Creating a function without `type`, or with the wrong one for where you will use it: a missing type is a `422`, and a wrong one fails later with a `422` (`<fn_...> is a <type> function; this needs a <type> function`) when you attach it.
- Re-sending an update after a `409` without `usage_fixes`: it is refused again. Add one entry per listed usage, or use `dry_run` to try first.
- Expecting a "run this function now" tool over MCP: there is none. Functions are invoked by agents at runtime; use `fertigai_functions_test` for dry runs, or `fertigai_scheduled_functions_create` for a real run at a future time.
- Expecting a tool that creates or rotates a function key, or shows a key's value: keys are managed in the portal.

Writes need Agents-Edit. Creating a function, changing its `script`, `visual_graph`, `http_request` or `type`, `usage_fixes` that set values or bindings on a task trigger or touch `connection_bindings` or a secret parameter value, scheduling a run, and `fertigai_functions_test` also need Integrations, because scripts can read workspace secrets. Creating a `post_conversation` function or changing its code or type, `usage_fixes` on its post-conversation attachments (which also need Integrations), and a test with `conversation_public_id` also need Conversations-View. A task trigger fix also needs the Tasks product and Tasks-Edit (see Stale usages). Schema-only edits (name, description, parameters) need Agents-Edit only.
