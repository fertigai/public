# Integrations, connections, MCP servers and sources (fertigai_integrations_*, fertigai_connections_*, fertigai_mcp_servers_*, fertigai_integration_sources_*)

## Overview
- An **integration** is a ready-made function from the catalogue (built-in entries plus any integration source installed in the workspace). Like your own functions it has a `type` (`tool`, `pre_conversation`, `post_conversation` or `general`, see functions.md). You do not create or edit it; you attach it to an agent branch by its **key** and pick which workspace connection fills each **connection role** it declares. Integrations are not in `fertigai_functions_list`; that lists your own custom functions.
- A **connection** (`conn_...`) holds the credentials for one external system, for example a helpdesk account. Integrations and functions read it through a connection role.
- A **remote MCP server** (`mcp_...`) is an external MCP endpoint whose tools become workspace functions.
- An **integration source** (`isrc_...`) is a published package of connection types and function presets that a workspace installs.
- A **function preset** is a catalogue function that scripts call directly.

Credentials are **write-only**: connection fields and MCP bearer tokens go in on create, reconnect or update, and no tool ever returns them.

Shared MCP conventions (ids, pagination, errors, permissions) are in the skill index (SKILL.md). Every tool here also takes an optional `workspace` slug, required only when the connection is org-wide (see SKILL.md / `fertigai_whoami`).

## Tools
**Catalogue**
| Tool | Args | Returns |
|---|---|---|
| `fertigai_integrations_list` | `search?`, `letter?`, `type?`, `locale?`, `cursor?`, `page_size?` | function catalogue entries |
| `fertigai_integrations_get` | `key`, `locale?` | one function entry with `parameter_schema` |
| `fertigai_integration_functions_test` | `key`, `params?`, `connection_bindings?`, `confirm_write?` | one test run of a `tool` entry and its `effect` |
| `fertigai_integration_presets_list` | `locale?` | the function presets scripts can call |

**Connections**
| Tool | Args |
|---|---|
| `fertigai_connections_catalogue` | `locale?` |
| `fertigai_connections_list` | none |
| `fertigai_connections_get` | `id` |
| `fertigai_connections_create` | `slug`, `name`, `fields` |
| `fertigai_connections_disconnect` | `id` |
| `fertigai_connections_reconnect` | `id`, `fields` |
| `fertigai_connections_delete` | `id` |
| `fertigai_connections_setup_get` | `id` |
| `fertigai_connections_setup_action` | `id`, `action_id` |
| `fertigai_connections_mail_hook_regenerate` | `id`, `key`, `idempotency_key?` |

**Remote MCP servers**
| Tool | Args |
|---|---|
| `fertigai_mcp_servers_list` | `include_tools?` |
| `fertigai_mcp_servers_get` | `id` |
| `fertigai_mcp_servers_create` | `name`, `slug`, `mcp_url`, `transport`, `auth_kind`, `bearer_token?`, `auto_sync?` |
| `fertigai_mcp_servers_update` | `id`, `name`, `slug`, `mcp_url`, `transport`, `auth_kind`, `bearer_token?`, `auto_sync?` (full replace) |
| `fertigai_mcp_servers_delete` | `id` |
| `fertigai_mcp_servers_sync` | `id` |
| `fertigai_mcp_servers_functions` | `id` |

**Integration sources**
| Tool | Args |
|---|---|
| `fertigai_integration_sources_catalogue` | `cursor?`, `page_size?` |
| `fertigai_integration_sources_list` | `cursor?`, `page_size?` |
| `fertigai_integration_sources_install` | `source_id` |
| `fertigai_integration_sources_uninstall` | `source_id` |
| `fertigai_integration_sources_set_version` | `source_id`, `version_id` |

`letter` is one of `A`..`Z` or `#` (names that start with anything else). `type` keeps the entries of one function type (`tool`, `pre_conversation`, `post_conversation` or `general`). Pass `locale` (for example `de`) to either tool for translated names and descriptions; the default is English. The list omits `parameter_schema`; call the `get` tool for the entry you are about to attach.

## A catalogue entry
```
{ key: "zendesk_create_ticket_post", name: "Create Zendesk ticket", description: "...",
  type: 3, family: "zendesk_create_ticket",
  category: "ticketing", icon: "...", source: "zendesk" | null,
  connections: [ { role: "default", slug: "zendesk", required: true,
                   connected: [ { public_id: "conn_...", name: "Support desk" } ] } ],
  attachable: true, effect: "READ" | "WRITE", write_guard: "confirm" | null,
  parameter_schema: { ... }   // get only
}
```
- `type`: where the entry can be attached, as a number like a function's: `1` tool, `2` pre_conversation, `3` post_conversation, `4` general. Attaching it to a slot of another type fails with a `422`.
- `family` (absent when the entry has no variants): one integration step can ship several type variants, each its own entry with its own `key`, grouped by (`source`, `family`). A `family` is scoped to its `source`: two sources may use the same family, so never group by `family` alone. For example the Zendesk ticket steps are `post_conversation` presets: `zendesk_create_ticket_post`, `zendesk_update_ticket_post` and `zendesk_delete_ticket_post`, in the families `zendesk_create_ticket`, `zendesk_update_ticket` and `zendesk_delete_ticket`. Attach the variant whose `type` fits the slot.
- `connections`: the roles the script reads through `ctx.connections[role]` (`ctx.connection` is the `default` role). `slug` is the connection type; `connected` lists the workspace connections of that type you can bind. An entry with an empty `connections` needs no connection. Custom functions declare their roles the same way (functions.md) and are bound through the same `connection_bindings`.
- `parameter_schema.parameters[].ui` (get only): how the portal's attach form shows a parameter: `label`, `help`, `picker`, `scope_param`, `setup_only`, `advanced`, `choice_labels`, `default_value`. The model never sees these hints. A `setup_only` parameter is configured when you attach the entry, not by the model: give it a `Static` source (see attachments.md).
- `effect`: `READ` when running the entry only reads, `WRITE` when it can change data in the connected system (create, send, book, cancel). Treat any other value as `WRITE`. An entry from an installed source that declares none reports `WRITE`.
- `write_guard` (`null` for most entries): the key of a boolean parameter. The entry writes only when that parameter is `true`, and otherwise only previews.
- `attachable`: every required role has at least one connected candidate and the entry can run. You can attach an entry whose required role has no candidate; it stays attached and is skipped at runtime until you bind one.

## Attaching
- **`tool` entries**: through `fertigai_agent_branch_configure` (attachments.md). An entry in `functions.branch` or `functions.nodes[...]` carries `integration_key`, optional `label`, `parameter_values` and `connection_bindings`; exactly one of `function_id`, `system_tool_type`, `integration_key`.
- **`post_conversation` entries**: an entry with `integration_key` in `fertigai_agent_branch_post_conversation_functions_replace` (agents.md, Post-conversation); its `parameter_values` take a `Static` or `Secret` source only.

`connection_bindings` is `[{ "role": "<role>", "connection_public_id": "conn_..." }]`, one entry per role you bind; every required role must be bound or the call fails with 422. `label` (max 80 characters) is shown instead of the catalogue name and lets you attach the same integration twice with different connections.

## Example
```
fertigai_integrations_get { "key": "zendesk_create_ticket_post" }
fertigai_agent_branch_post_conversation_functions_get { "agent_id": "agt_...", "branch_id": "abr_..." }
fertigai_agent_branch_post_conversation_functions_replace {
  "agent_id": "agt_...", "branch_id": "abr_...",
  "functions": [ /* every entry the get returned, then: */
    { "integration_key": "zendesk_create_ticket_post", "label": "Support desk",
      "parameter_values": { "subject": { "source": { "Static": { "value": "Call follow-up" } } } },
      "connection_bindings": [ { "role": "default", "connection_public_id": "conn_..." } ] } ]
}
```

## Connections
**Types.** `fertigai_connections_catalogue` lists the connection types the workspace can create (built-in types plus those of installed integration sources): `data.presets` and `data.categories`. Each type has `slug`, `name`, `description`, `category`, `enabled`, `kind` (`1` = credentials, `2` = OAuth), `has_setup` (a connection of this type has a setup page, see Setup pages below) and the credential `fields` (`key`, `label`, `kind`: `1` text, `2` password, `3` email, `4` URL, `5` subdomain; `required`, `placeholder`, `helper_text`, `kind_data`). Pass `locale` (for example `de`) for translated names and descriptions; the default is English.

**Only credential types can be created over MCP.** A type with `kind: 2` (OAuth) needs a sign-in in the browser: tell the user to connect it in the portal.

**Create.** `fertigai_connections_create { slug, name, fields }`: `slug` is the type's slug, `name` a display name, and `fields` an object keyed by the type's `fields[].key` with string values. The credentials are stored encrypted and never returned. A workspace can have several connections of one type (for example a production and a sandbox account). `404` for a type the workspace's catalogue lacks; `422` for a disabled type or a missing or invalid field.

**Read.** `fertigai_connections_list` returns every connection in `data.data` (not paginated); `fertigai_connections_get` returns one. Each has `id`, `slug`, `name`, `status` (`1` connected, `2` disconnected), `secret_public_id` (the `sec_` id of the stored credentials, never their value) and timestamps.

**Use.** Bind a connection to a role through `connection_bindings` when you attach an integration or a function (see Attaching above, functions.md). Scripts read it as `ctx.connections[role]` and name it by role in integration preset calls (scripting.md, Connections for an integration preset).

**Rotate or pause.**
- `fertigai_connections_disconnect { id }` deletes the stored credentials and sets `status` to disconnected. The connection and its bindings stay, but integrations that use it cannot reach the external system until it is reconnected. A recurring run the connection keeps (functions.md, Runs a connection keeps) ends shortly after the disconnect and starts again on reconnect.
- `fertigai_connections_reconnect { id, fields }` stores a full new credential set and sets `status` to connected. Use it to rotate the credentials of a connected connection too. `422` when its type is no longer available to the workspace.

**Delete.** `fertigai_connections_delete { id }` removes the connection and its credentials permanently. `409` while an attachment role or a function key still uses it, or a function's saved script names it as a connection id (`options.connections`, scripting.md): the message counts each. Rebind or remove those, or change or delete those functions, first. Deleting it also removes the scheduled runs, functions, mail hooks and secrets it keeps.

**What a connection keeps.** Some connection types come with their own scheduled runs, functions, mail hooks and secrets. Each carries `managed_by` (`{ "kind": "connection", "id": "conn_...", "key": "..." }`) and is read-only: a change answers `409` (`managed-by-connection`). The list tools hide them unless you pass `managed: true` (functions.md, webhooks-and-mail-hooks.md, secrets.md).

**A new mail hook address.** `fertigai_connections_mail_hook_regenerate { id, key, idempotency_key? }` gives a mail hook the connection keeps a new random address and returns the hook with its new `receiving_address`. `key` is the hook's `managed_by.key` (`fertigai_mail_hooks_list` with `managed: true`). The old address stops working at once, so ask the user before you call it, and tell them to update whatever sends mail to the old address. A retry with the same `idempotency_key` (1 to 128 printable ASCII characters) returns the same address; without one, each call rotates again. `404` for an unknown connection or a `key` it keeps no hook under; `409` when another regenerate overtook a retry.

```
fertigai_connections_catalogue {}
fertigai_connections_create {
  "slug": "zendesk", "name": "Zendesk production",
  "fields": { "subdomain": "acme", "email": "ops@example.com", "api_key": "<api-key>" }
}
```
Take the field keys from the type's `fields` in the catalogue; the keys above are only an example.

### Setup pages
Some connection types need one more step after the credentials are stored, which their provider drives: for example confirming a sign-in in the provider's own account, or choosing which account or location to use. These types have `has_setup: true` in `fertigai_connections_catalogue`, and each of their connections has a setup page.

- `fertigai_connections_setup_get { id }` returns the connection's current setup page in `data`. The provider defines its content, so read it as free-form JSON: it typically holds a status (for example ready, pending or needing attention), values or steps for the user, and, while the setup is not finished, one `action` with an `id` and a label. Each call asks the provider live; call it again to see progress.
- `fertigai_connections_setup_action { id, action_id }` runs that action and returns the fresh setup page. `action_id` must be the `action.id` the current page offers: read the page first, and pass the id exactly as it is. Any other id is `404`. The action calls the provider, so it can have side effects there (it may, for example, send a confirmation request to the account). Run it only when the user asks for that step.

Errors for both: `404` for a connection whose type has no setup page (or an `action_id` the page does not offer); `422` for a disconnected connection (reconnect it first); `502` when the provider's setup failed, `503` when it is unavailable and `504` when it timed out. Try again later; after an action failed this way, read the page again before you repeat it, as the provider may have acted anyway.

```
fertigai_connections_setup_get { "id": "conn_..." }
// data: { "status": "pending", ..., "action": { "id": "send_confirmation", "label": { ... } } }
fertigai_connections_setup_action { "id": "conn_...", "action_id": "send_confirmation" }
```
The fields and the action id above are only an example; use what the page returns.

## Remote MCP servers
A remote MCP server's tools become workspace functions: one read-only function per tool, listed by `fertigai_functions_list` with `source: "mcp"` (functions.md). Attach them to a branch like any function. Scripts call a tool directly as `mcp["<slug>"]["<tool>"](params)` (or `mcp.<slug>.<tool>(params)` when the slug has no `-`).

Fields:
- `name`: display name.
- `slug`: the name scripts call the server by. Lowercase letters, digits, `-` and `_`, starting and ending with a letter or digit, unique in the workspace (`409` on a duplicate).
- `mcp_url`: the public `https` URL of the MCP endpoint. A private or loopback address is rejected with `422`.
- `transport`: `STREAMABLE_HTTP` or `SSE`.
- `auth_kind`: `NONE` or `STATIC_BEARER_TOKEN`. OAuth servers cannot be added over MCP; tell the user to add them in the portal.
- `bearer_token`: write-only, never returned. Required with `STATIC_BEARER_TOKEN` on create, empty with `NONE`.
- `auto_sync`: re-discover the tools in the background, about once an hour. Absent: on for create, unchanged on update.

**Create.** `fertigai_mcp_servers_create` connects to the server once to discover its tools and creates one function per tool. `424` when the server cannot be reached or offers more than 1000 tools.

**Read.** `fertigai_mcp_servers_list` returns `data.servers`; `fertigai_mcp_servers_get` returns one server. Each has `id`, `slug`, `name`, `mcp_url`, `transport` (`1` = `STREAMABLE_HTTP`, `2` = `SSE`), `auth_kind` (`0` = `NONE`, `1` = `STATIC_BEARER_TOKEN`), `auto_sync`, `tool_count`, `last_synced_at` and `last_sync_error`. Responses use the numbers; requests take the names. Pass `include_tools: true` to the list to embed each server's tools (name, description, `input_schema`). `fertigai_mcp_servers_functions { id }` lists the functions generated from the server.

**Update.** `fertigai_mcp_servers_update` is a **full replace**: send `name`, `slug`, `mcp_url`, `transport` and `auth_kind` as they should be (read them with `get` first). An empty `bearer_token` keeps the stored token. An update does not re-discover the tools: call `fertigai_mcp_servers_sync` after you change the URL or the authentication. A new `slug` or `name` renames the generated functions, and agents that use them follow; update scripts that call the old slug.

**Sync.** `fertigai_mcp_servers_sync { id }` re-discovers the tools now: a new tool gets a function, and the function of a tool the server no longer offers is retired. It returns the server and its tools; `424` when the server cannot be reached.

**Delete.** `fertigai_mcp_servers_delete { id }` removes the server, its token and its generated functions permanently, and agents that used those functions lose them.

```
fertigai_mcp_servers_create {
  "name": "Order lookup", "slug": "orders",
  "mcp_url": "https://mcp.example.com/mcp",
  "transport": "STREAMABLE_HTTP", "auth_kind": "STATIC_BEARER_TOKEN",
  "bearer_token": "<token>"
}
```

## Testing an entry
`fertigai_integration_functions_test` runs one `tool` entry once, as an agent's tool call would, without attaching it. Nothing is stored. It runs for real: a `WRITE` entry changes data in the connected system, and this tool cannot undo that.
- Read the entry with `fertigai_integrations_get` first: `params` follow its `parameter_schema`, and `connection_bindings` names one connection per role (`[{ "role": "default", "connection_public_id": "conn_..." }]`, from that role's `connected` list). An entry with no `connections` needs no bindings.
- `confirm_write` defaults to `false`. When the run would write (`effect` is `WRITE`, or its `write_guard` parameter is `true` in `params`), first tell the user what the call will do and with which connection, and send `confirm_write: true` only after they explicitly approve that specific call. Never set it on your own, and never carry an earlier OK over to another call. Without it the call fails with `422 write-confirmation-required` and nothing runs.
- An entry with a `write_guard` runs as `READ` while that parameter is not `true`, so you can preview without confirmation.
- The result is `{ outcome, data | error, logs, duration_ms, warnings, effect }`, as `fertigai_functions_test` returns it (functions.md), plus the run's `effect`. Connection credentials are replaced with `[redacted]`.
- Errors: `404 integration-not-found` for a key the workspace's catalogue doesn't list (an entry of a feature your organization's managers haven't enabled is not listed); `422 preset-type-not-testable` for an entry whose `type` is not `tool`; `422 parameter-validation-failed` when `params` don't fit the schema; a `422` for bindings that don't fit the entry's roles (a missing required role, a connection of another type, or one that is not connected).
- Test runs count against a limit of 30 per minute per user, shared with the other test tools. A `429` says when to call again; nothing ran.
- A `504` (the run took too long) does not prove that a write didn't happen. Check the connected system before you run it again.

Example: a read, then a write the user approved.
```
fertigai_integrations_get { "key": "crm_find_contact" }
fertigai_integration_functions_test { "key": "crm_find_contact", "params": { "email": "jane@example.com" },
  "connection_bindings": [ { "role": "default", "connection_public_id": "conn_..." } ] }
// effect WRITE: ask the user, then, after their OK for this call:
fertigai_integration_functions_test { "key": "crm_create_contact", "params": { "name": "Jane Doe" },
  "connection_bindings": [ { "role": "default", "connection_public_id": "conn_..." } ], "confirm_write": true }
```
The keys above are examples; take them from the catalogue.

## Integration sources
An integration source adds its connection types and function presets to the workspace catalogue.

- `fertigai_integration_sources_catalogue` lists the sources the workspace can install (paginated): `id` (`isrc_...`), `slug`, `name`, `publisher`, `repository_url`, `latest_version_id` (`isrv_...`), `latest_version`, `installed` and `latest_version_is_newer` (an installed source has a newer approved version).
- `fertigai_integration_sources_list` lists the installed sources (paginated): `id`, `slug`, `name`, `publisher`, `installed_version_id`, `installed_version`, `suspended` and `installed_at`. The integrations of a suspended source stop working.
- `fertigai_integration_sources_install { source_id }` installs the newest approved version; you cannot pick another version at install. `409` when the source is already installed or suspended; `422` when it has no approved version.
- `fertigai_integration_sources_set_version { source_id, version_id }` moves an installed source to another approved version of the same source, to upgrade or roll back. Over MCP the only version ids you can see are `latest_version_id` from the catalogue and `installed_version_id` from the list. Functions already created from the source do not change. `422` for a version that is not approved.
- `fertigai_integration_sources_uninstall { source_id }` removes its connection types and presets from the catalogue; functions already created from it keep working. `409` while a connection of one of its types exists: delete those connections first.

## Function presets
`fertigai_integration_presets_list` returns `presets[]` (not wrapped in `data`): every catalogue function a script can call, with `key`, `provider`, `local_name`, `name`, `description`, `parameter_schema` and `connections` (its roles). Pass `locale` (for example `de`) for translated names and descriptions. `provider` is the connection type's slug, or `standalone` for a preset that needs no connection.

A preset is not copied into a function. Use it in one of two ways:
- attach the catalogue entry to a branch by `integration_key` (see Attaching above);
- call it from your own function's script (scripting.md):

```javascript
export async function run(ctx) {
  // A preset with a connection: name one of this function's connection roles
  // (or a conn_ id) first.
  const ticket = await integrations.zendesk.get_ticket('default', { ticket_id: ctx.params.ticket_id });
  // A preset without a connection.
  const now = await integrations.standalone.now_iso({});
  return { status: 200, data: { ticket, now } };
}
```
The provider and preset names above are examples; take them from `provider` and `local_name` in the list.

## Common mistakes
- Looking for integrations in `fertigai_functions_list`: they are not there; use the catalogue tools.
- Creating a copy of an integration with `fertigai_functions_create`: unnecessary; attach by key.
- Sending a top-level `connection_public_id`: every attachment binds through `connection_bindings` with the role name.
- Binding a connection of the wrong type: the `connection_public_id` must come from that role's `connected` list (same `slug`).
- Creating a connection of an OAuth type (`kind: 2`) or an MCP server with OAuth. Neither works over MCP; tell the user to use the portal.
- Expecting a connection's credentials or an MCP server's token in a response. They are write-only; ask the user again if they are needed.
- Sending only the changed fields to `fertigai_mcp_servers_update`. It replaces the server's settings: send every field.
- Changing an MCP server's URL or token and not calling `fertigai_mcp_servers_sync`.
- Deleting a connection that is still bound (409), or uninstalling a source while connections of its types exist (409).
- Running a setup action with an id the current setup page does not offer (404), or running one the user did not ask for: it acts in the provider's system.
- Regenerating a connection's mail hook address without the user's OK: the old address stops working at once.
- Sending `confirm_write: true` to `fertigai_integration_functions_test` without the user's explicit OK for that specific call, or retrying a write after a `504` without checking the connected system.
- Inventing a source version id. Only `latest_version_id` and `installed_version_id` are known.

Permissions: the integration catalogue and function presets need Agents-View. Testing a catalogue entry needs Agents-Edit and Integrations. The connection types, connections (setup pages and actions and mail hook addresses too) and integration sources (lists, install, uninstall and version changes) need Integrations. MCP server reads (list, get, functions) need Agents-View; their changes and sync need Integrations.
