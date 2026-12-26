# fertig.ai script environment (functions)

## Overview
Every function type runs the SAME sandboxed JavaScript: an ES module with a single `run(ctx)` export, executed in a sandboxed runtime targeting **ECMAScript 2024**. There is no DOM, no Node.js, no `require`, no npm imports, and no timers (`setTimeout`/`setInterval`); the only capabilities are the built-in primitives below. What differs between the function types (`tool`, `pre_conversation`, `post_conversation`, `general`) is the `ctx` payload and what happens to the returned `data` (see functions.md).

**TypeScript is accepted**: scripts may use type annotations, which are stripped before execution (types are editor-only, never enforced at runtime). Only erasable syntax is allowed - `enum`, `namespace`, constructor parameter properties, `<T>expr` assertions, and decorators are rejected at save time. Plain JavaScript works unchanged.

## Entry point
```ts
export async function run(ctx) {
  // ...your logic...
  return { status: 200, data: { ok: true } }
}
```
The export MUST be an async function named `run`, and the return value must be JSON-serializable. **`await` every asynchronous primitive**: if `run` returns while an outbound call (mail, http, tasks, ...) is still pending, the run fails with a "missing `await`" error.

## ctx.event: what triggered this run
`ctx.event.type` identifies the trigger: `agent-invocation`, `mailhook` (with `hook_id`), `task-trigger` (with `trigger_id`; the task is `ctx.task`), `pre-conversation` (pre_conversation functions), `post-call-analysis` (post_conversation functions), `manual-test` (editor/test runs, with `surface`), or `function-call` (invoked by another script, with `caller: { kind, id?, depth, params }` and a `parent` chain back to the original trigger). Extra fields sit directly on `ctx.event`.

## Built-in primitives
Global; the same set is available to every function type.

**HTTP**
- `fetch(url, init?)` -> `{ status, ok, statusText, headers, body /* string */, error? }`. Low-level; `init` = `{ method?, headers?, body? }`. Never throws on network failure: you get `status: 0` with `error` set. Fixed 15 s per-request timeout.
- `http.get/delete(url, init?)`, `http.post/put/patch(url, body?, init?)` -> `{ status, data }`. Higher-level JSON client: serializes the body, and parses the response into `data` when its `Content-Type` is JSON (otherwise `data` is the text). `init` = `{ headers?, timeoutMs? }` (default 15 s). Unlike `fetch`, THROWS when the request fails; a 4xx or 5xx status is returned, not thrown, so check `status`.
- These are plain objects, not web `Response`s: there is no `res.json()`, `res.text()` or `res.headers.get()`. With `fetch`, use `JSON.parse(res.body)`, and header names in `res.headers` are lowercase. `URL`, `URLSearchParams`, `Headers` and `FormData` don't exist: build query strings and form bodies with `encodeURIComponent`, and pass `fetch` a string `body` (any other value is not sent).

**Secrets**
- `secrets.get(name)` -> `Promise<string>`. The decrypted workspace secret, or `""` if missing (never throws). A function reads only the secrets its saved script names with a literal key (`secrets.get("KEY")`, also a visual Get secret node or an HTTP `{{secrets.KEY}}`), bound when a member with Integrations access saves the code; any other key, a computed key, or a script changed since then reads as missing until such a member saves it again. A Test run by such a member reads any workspace secret.

**Logging**
- `log.info/warn/error(message, fields?)` - structured log entries; `console.log/info/warn/error` are equivalent. Not variadic; put extra data in the `fields` object.

**Date and time**
- `time.now(tz?)`, `time.from(input, tz?)` (epoch ms, ISO 8601 string, or `Date`), `time.parse(text, format, tz)` (strftime; `tz` is required) -> an immutable, timezone-aware time value: `{ iso, epochMs, timezone, year, month /* 1-based */, day, hour, minute, second, weekday /* 0=Sun */, weekdayName }`.
- Methods (each returns a new value): `.add(delta)` / `.subtract(delta)` with `{ weeks?, days?, hours?, minutes?, seconds? }` (unknown keys throw), `.startOfDay()`, `.tz(zone)`, `.format(fmt, locale?)` (default `"en"`). DST-aware: a nonexistent wall-clock time throws.

**Mail**
- `mail.send({ to, cc?, bcc?, replyTo?, subject, body?, html?, template?, variables?, attachments? })` -> `{ status, mailId?, error? }`. Managed relay: the From address is platform-fixed, use `replyTo`. At least one of `body`/`html`/`template` (a stored mail-template slug; `variables` fills its placeholders); `template` and `html` are mutually exclusive. `attachments` is an array of `{ filename, contentType, content | contentBase64 }`: each entry needs a `filename` (no `/`, `\` or line breaks), a `contentType` (a MIME type such as `application/pdf`) and exactly one of `content` (text) or `contentBase64` (binary). Caps: 50 recipients; 10 attachments with 2,000,000 bytes (decoded) in total; `body`, `html`, `variables` and attachments together 2,400,000 bytes. Exceeding a cap or passing a malformed entry throws; an empty file returns `status` 422. A delivery failure returns a 4xx/5xx `status` (does not throw).
- `mail.smtp({ host, port /* 465 or 587 */, user, pass, from, subject, to, cc?, bcc?, text?, html?, template?, variables?, attachments? })` -> `{ status, data: { messageId, error } }`. `attachments` has the same shape as for `mail.send`, up to 10 files and 10 MiB in total. Sends through your own SMTP server; throws on bad arguments or connection failure.

**LLM**
- `llm.send(prompt, opts?)` -> `Promise<string>`. `opts` = `{ model?, temperature?, maxTokens? }`.
- `llm.sendStructured(prompt, schema, opts?)` -> `Promise<object>`. `schema` is a field map (value = a description string, or `{ type, description }`; `type` is `string`|`number`|`integer`|`boolean`, with a `[]` suffix for arrays; a nested object nests the map). Every schema field is required in the reply. Both throw on failure.

**Other functions**
- `functions.invoke(key, params?, options?)` -> `{ status, data }`. Calls another workspace function by its `key` (the slug shown in `fertigai_functions_get`, not the `fn_` id). The target must be a `tool` or `general` function. `options.connections` gives it connections (see Connections for a called function below); without it the target runs with none. The result wraps the target's own: the outer `status` says whether the call ran, and `data` is what the target returned. A target that returns `{ status: 404, data }` gives the caller `{ status: 200, data: { status: 404, data } }`, so check `status` first, then `data.status`, and read the payload from `data.data`. The outer `status` is `200` for any returned value, `500` when the target throws and `504` when it times out (neither throws in the caller); a call refused before the target runs returns its `status` (for example `422`). On any outer status but `200`, `data` is a problem whose `detail` names the reason. A target of another type is the exception: the call (`schedule` too) throws an error with `error.code` `"wrong_function_type"`. Nesting is capped at 3 levels. The target's parameters are kept in its run history, so never pass credentials as params: bind the connection instead.
- `functions.schedule(key, runAt, params?, options?)` -> `{ id, runAt }`. Runs a `tool` or `general` function at `runAt` (an ISO 8601 string or a `Date`) with `params` as its `ctx.params`. `options` = `{ everySeconds?, jitterSeconds?, connections? }`: with `everySeconds` (at least 300) it runs again every that many seconds until the pending run is cancelled; `jitterSeconds` (at most `everySeconds`) adds a random 0 to that many seconds to each interval; `connections` works as for `invoke`. Throws when the call is refused, with the reason in the message. The run shows up in `fertigai_scheduled_functions_list`.
- `functions.unschedule(id)` -> `Promise<void>`. Cancels a run created with `schedule`; fails once it has started.

**Connections for a called function**
`options.connections` maps each connection role the called function declares to the connection it runs with, at most 8 entries. The value is either one of the calling function's own roles, which passes on the connection the calling run holds under that role, or a connection id (`conn_...`). The called function reads it as `ctx.connections[role]` (`ctx.connection` for `default`). Roles you leave out stay unbound, and a call that leaves a required role of the called function unbound is refused, even when it names no connections at all.
```ts
// Caller: a general function whose saved `connections` are
//   [{ "role": "default", "slug": "<helpdesk type>", "required": true },
//    { "role": "crm", "slug": "<crm type>", "required": true }]
// Callees: the tool `crm_lookup` and the general function `crm_followup`, each with
//   [{ "role": "default", "slug": "<crm type>", "required": true }]
export async function run(ctx) {
  const found = await functions.invoke('crm_lookup', { phone: ctx.params.phone }, {
    connections: { default: 'crm' },
  })
  if (found.status !== 200) return { status: found.status, data: found.data }
  if (found.data.status !== 200) return { status: found.data.status, data: found.data.data }
  await functions.schedule('crm_followup', new Date(Date.now() + 3600 * 1000), { phone: ctx.params.phone }, {
    connections: { default: 'crm' },
  })
  return { status: 200, data: found.data.data }
}
```
- **Role values** pass on what the calling run holds: the connection bound to the caller's role by its attachment, key, task trigger, scheduled run or test. A role the caller declares but this run holds no connection for (an optional one left unbound) leaves the called role unbound.
- **Connection ids** count only when the caller's saved script names them as a literal string written inline in the call (`functions.invoke(key, params, { connections: { default: 'conn_...' } })`; a map or options object built elsewhere does not count) and the script was saved by a member with the Integrations admin permission. A computed id (a variable, `ctx.params`, a template with substitutions), an id the saved script does not contain (for example only in an unsaved draft you test), an id of another workspace, and every id after a member without that permission changes the script are refused until such a member saves the script again. Prefer role values; they also work in copied functions and integration sources.
- The roles and ids are checked against the caller as saved, so save the caller before you test a chained call with `fertigai_functions_test` (its `function_id` and `connection_bindings` bind the caller's roles for the test).
- A scheduled run stores the resolved connections, so every run of a series uses them; `fertigai_scheduled_functions_get` and `fertigai_scheduled_functions_list` show them as `connection_bindings`. A deleted connection behind a required role ends the series.
- The called run's `ctx.event.connections` (and `trigger_event.connections` in `fertigai_function_executions_get`) lists `[{ role, connection_id }]`. Credentials are never stored in run history.
- An `options.connections` that is not an object of strings with role-name keys, or has more than 8 entries, throws `TypeError: connections must map role names to roles or connection ids` before the call.

A refused binding fails the call before the target runs: `invoke` returns `422` with problem type `connection-binding-invalid` and `schedule` throws. The `detail` starts with a code:

| Code | Meaning |
| - | - |
| `connection_not_allowed:<role>` | The called function declares no such role. |
| `caller_role_unknown:<value>` | The value is neither a role of the calling function nor a `conn_` id. |
| `connection_not_granted:<id>` | The id is not a literal of the caller's saved script, was saved by a member without the Integrations admin permission, or is not a connection of this workspace. |
| `connection_not_found:<id>` | The connection the calling run holds under that role is gone. |
| `connection_type_mismatch:<got>:<want>` | The connection's type differs from the role's type (the caller's or the called function's). |
| `connection_disconnected:<id>` | The connection is not connected. |
| `connection_required:<role>` | A required role of the called function is left unbound. |

A built-in integration preset that needs extra permissions also refuses with `connection-permission-required` when the bound connection does not grant them.

A visual `call_function` node binds connections the same way through its `connection_bindings` (functions.md, Visual call_function node).

**Tasks**
- Bodies are the task REST bodies with snake_case keys (see tasks.md); an unknown key throws. `task` is a task id (`tsk_...`), a migrated ticket id (`tkt_...`), or a key such as `"SUP-12"`. Scripts act for the workspace, so private task types are included. Writes from a script that a task trigger started (directly or through scripts it called) do not fire task triggers again.
- `tasks.create({ type_id?, title, description?, status_id?, priority?, assignee_user_id?, assigned_group_id?, requester_user_id?, requester_contact_id?, parent?, fields?, label_ids?, tags?, source? })` -> the task. `type_id` is a `tty_` id or a type key (omitted: the built-in type); `priority` is `NONE`|`URGENT`|`HIGH`|`MEDIUM`|`LOW` (default `NONE`); `fields` is keyed by field key; `source` defaults to `PHONE` inside a conversation, else `WEB`. With no requester on a call, the caller's contact becomes the requester, and the run's conversation is linked. Retries are deduplicated: one call creates at most one task. `agentic_worker_id` (here and on `tasks.update`, where `""` removes the worker) needs a saved function: the call is refused unless whoever saved the function last could assign agentic workers then (Agentic Workers-Edit) and still can.
- `tasks.update(task, { title?, description?, status_id?, priority?, assignee_user_id?, assigned_group_id?, requester_user_id?, requester_contact_id?, parent?, type_id?, fields?, labels_add?, labels_remove?, tags_add?, tags_remove?, conversations_link?, conversations_unlink? })` -> the task. Omitted keys stay unchanged; `""` clears; `fields` merges by key and `null` clears one. Sent once, never retried: after a timeout, check with `tasks.get` before retrying.
- `tasks.comment(task, body)` -> the comment event. Markdown; `[@Name](mention:usr_...)` mentions and subscribes a member. Sent once, never retried.
- `tasks.get(task)` -> the task, or `null` when it does not exist (does not throw).
- A task is returned as the REST API serves it: `{ id, key, number, type_id, title, description, status_id, status_category, priority, assignee, assigned_group_id, requester_user, requester_contact, parent_task_id, field_values /* keyed by field id */, label_ids, tags, source, created_via, legacy_ticket_id, conversation_ids, created_at, updated_at, ... }`.
- `tickets.create({ template, title, fields?, requester?, priority?, statusId? })` is a legacy alias: it creates a task in the task type migrated from the ticket template `template` and returns `{ id /* tsk_... */, created }`. New scripts use `tasks.create`.

**Custom object records**
- `objects.query(kind, { filter?, search?, externalId?, cursor?, limit? /* 1-100 */ })` -> `{ records, nextCursor, hasMore }`. `filter` is an equality map of scalar values.
- `objects.get(kind, id)` -> record or `null` (missing is not an error).
- `objects.create(kind, { name, externalId?, data? })` / `objects.update(kind, id, { name?, externalId?, data? })` -> the record. `update` merges `data` key by key; a `null` value clears that key.
- `objects.delete(kind, id)` -> `boolean` (`false` when already gone).
- A record is `{ id /* cor_... */, name, externalId, data, lookupNames, createdAt, updatedAt }`. `lookupNames` maps each `LOOKUP` field key to the linked record's `name` (`{}` when nothing is linked); it is read-only.
- `kind` is the key of a custom object type that already exists in the workspace (create types with `fertigai_custom_object_types_create`, see custom-objects.md).

**Short links**
- `urlshort.shorten(url, { ttlSeconds?, oneTime? }?)` -> `Promise<string>`, the short URL. The link belongs to the running workspace (or organization) and is listed on its Short links page, where it can be revoked; `ttlSeconds` sets when it expires, `oneTime` stops it after the first visit. Links expire after 90 days unless `ttlSeconds` is given (at most 365 days). Throws on an invalid URL.

**Opening hours**
- `schedules.isOpen(id, at?)` -> `Promise<boolean>`: whether the workspace's opening-hours schedule `id` (`sch_...`) is open at `at` (a `Date` or an ISO 8601 string with an offset; now when omitted), using the same weekly hours, date overrides, holidays and timezone as a call flow's opening-hours step. Throws for an unknown id.

**Counters**
- `counters.increment(key, amount = 1)` -> `Promise<void>`: adds `amount` (an integer from 1 to 1,000,000) to the workspace counter with that `key` (the counter's `key`, not its name or id; create counters with `fertigai_counters_create`, see counters.md). The increment records the run's conversation and agent (and, in a post-conversation function, the branch); the script cannot set them. Every call counts, and a run that is executed again (a test run included) counts again.
- Throws on an unknown or archived key, an invalid amount, a function without a workspace (an organization or global function), past 100 increments in one run, and while counters aren't enabled for the workspace.

**Transcript helper**
- `conversation.normalize(ctx)` -> `string` (synchronous, no `await`). Formats `ctx.transcript` into `Agent:` / `User:` lines.

**Encoding**
- `btoa(s)` / `atob(s)` / `base64Encode(s)` / `base64Decode(s)` - UTF-8-aware base64.

**Workspace integrations (dynamic, per workspace)**
- `ctx.connection` / `ctx.connections[role]`: decrypted credentials of the bound connection(s). `ctx.connections` is keyed by the role the integration or function declares; `ctx.connection` is the `default` role. `integrations.<provider>.<fn>(connection, params)` -> `Promise` calls an integration from a script (see Connections for an integration preset below); connectionless ones are `integrations.standalone.<fn>(params)`.
- `mcp.<server>.<tool>(params)` -> `Promise`. Calls a tool on an MCP server registered in the workspace.

**Connections for an integration preset**
The first argument of `integrations.<provider>.<fn>(connection, params)` names the connection for each role the preset declares. Pass one value for a preset with only a `default` role, or an object `{ <preset role>: value }` for a preset with several roles. Each value is either one of the calling function's own connection roles, which uses the connection the calling run holds under that role, or a connection id (`conn_...`). Prefer roles: the script then works unchanged wherever the function is attached with other connections.
```ts
// The calling function declares
//   [{ "role": "default", "slug": "<crm type>", "required": true },
//    { "role": "backup", "slug": "<crm type>", "required": false }]
// and the presets `crm.list_tickets` (role `default`) and `crm.copy_tickets`
// (roles `default` and `archive`) take <crm type> connections. Names are examples.
export async function run(ctx) {
  const tickets = await integrations.crm.list_tickets('default', { open: true })
  const both = await integrations.crm.copy_tickets({ default: 'default', archive: 'backup' }, {})
  return { status: 200, data: { tickets, both } }
}
```
A role the calling run holds no connection for (one the function doesn't declare, or an optional one left unbound) refuses the call with `422 connection-role-unbound`. The connection a role names is checked as an id would be: it must be in the workspace and of the preset role's type.

**Not implemented (throw if called):** `sms.send`.

## Sandbox limits
- Wall-clock timeout: 30 s (a caller may request less, never more).
- Memory 64 MB; stack 1 MB; script source max 64 KiB.
- Outbound calls per run: fetch + http 50, integrations 50, mcp 50, objects 50, `functions.invoke` 10, mail 10, `tasks.*` 20 (`create`, `update`, `comment` and `get` together), `tickets.create` 5, llm 5, `urlshort.shorten` 10, `schedules.isOpen` 20, `counters.increment` 100. Exceeding a quota throws a catchable error.
- HTTP response body cap 10 MiB.
- Private-network addresses are blocked for all outbound HTTP and SMTP.
- No DOM, no Node APIs, no timers, no `require`, no npm.

## ctx and return shape differ by function type
Every type returns `{ status: <int 100-599>, data: <any> }`. functions.md (Types) has each type's full `ctx` and what happens to `data`:
- **`tool`**: `ctx.params`, `event`, `connection(s)` (when another script calls it, only those the call binds in `options.connections`), and `conversation_id` / `agent_id` when an agent calls it, directly or through a `functions.invoke` chain.
- **`pre_conversation`**: the conversation about to start (channel, caller and called number, variables); `data` is the pre-conversation output.
- **`post_conversation`**: the finished conversation (`conversation`, `transcript`, `summary`, `classification`, `variables`, `workspace`), plus `params` and `event`.
- **`general`**: `ctx.params` and `event`, plus `mail` for a mail hook and `task` for a task trigger.
