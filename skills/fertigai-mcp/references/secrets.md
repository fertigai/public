# Managing secrets (fertigai_secrets_*)

## Overview
A **secret** is an encrypted key/value used by functions and integrations. Secrets are **write-only over this API**: you can create, update, run and delete them, and read their names, status and (for a dynamic secret) script, but no `fertigai_secrets_*` tool returns a secret's value. Functions can read secrets, though, and what one returns or logs is not masked in its run history (`fertigai_function_executions_get`), so a script should never return or log a secret.

A secret is one of two types, chosen at creation and fixed afterwards:
- **static** (the default): you set the value, and it stays until you set another.
- **dynamic**: a script produces the value, on create, on a schedule and on Run now. Use it for credentials that expire, such as OAuth client-credentials tokens or short-lived API sessions. Dynamic secrets are enabled per workspace by your organization's managers; while they are off, `type: "dynamic"` on create answers `404: dynamic secrets aren't enabled for this workspace.`, and update (of a script or schedule), run, test and runs answer a 404 that reads the same as an unknown secret's.

Static and dynamic secrets share one key namespace, and every consumer (`secrets.get` in scripts, secret parameters, connection credential fields) reads a dynamic secret exactly like a static one.

Shared conventions (ids, pagination, errors, permissions) are in the skill index (SKILL.md). Every tool here also takes an optional `workspace` slug, required only when the connection is org-wide (see SKILL.md / `fertigai_whoami`).

## Tools
| Tool | Args | Notes |
|---|---|---|
| `fertigai_secrets_list` | `search?`, `managed?`, `cursor?`, `page_size?` | metadata only: `id`, `key`, `type`, `description`, `created_at`, `managed_by`, and for a dynamic secret its status fields (below). No values, no scripts. Secrets a connection keeps are hidden unless `managed: true` (below). |
| `fertigai_secrets_get` | `id` | the same metadata for one secret, plus a dynamic secret's `script`. No value. |
| `fertigai_secrets_create` | `key`, `type?`, `description?`, static: `value`; dynamic: `script`, `schedule` | a dynamic secret runs its script once right away |
| `fertigai_secrets_update` | `id`, `description?`, static: `value`; dynamic: `script?`, `schedule?` | rotate a static value, or edit a dynamic secret |
| `fertigai_secrets_delete` | `id` | remove it (a dynamic secret's script and run history go with it) |
| `fertigai_secrets_run` | `id` | dynamic only: Run now, with the saved script |
| `fertigai_secrets_test` | `script`, `secret_id?` | dynamic only: run a draft script, before or after create, store nothing, get a masked result |
| `fertigai_secrets_runs` | `id`, `cursor?`, `page_size?` | dynamic only: run history, newest first |

## Dynamic secrets

### The script
An ES module (TypeScript accepted) exporting `run(ctx)` that returns:

```ts
{ status: number, data: string }
```

This is the `{ status, data }` envelope every function type returns (see functions.md), with an HTTP-style `status` from 100 to 599.
- A 2xx `status` needs `data`: a non-empty string of at most 64 KB. It replaces the value atomically. To store JSON, `JSON.stringify` it.
- Any other `status` is a failed run and keeps the current value; a string `data` (cut to 1 KB) becomes the error message in the run history and `last_error`.
- A throw, a timeout (30 s), an empty or oversized `data` on a 2xx, or any other shape is a failed run with a descriptive message.

The run's outcome, not the script's `status`, is what the tools report: `last_status` and each run's status are `success` or `error`.

`ctx` holds `ctx.trigger` (`create`, `schedule`, `run_now` or `test`), `ctx.workspace.id` and `ctx.secret.key` (absent when testing a draft for a secret that doesn't exist yet). In TypeScript, the types are `SecretCtx` and `SecretResult`. The script has the bindings a general function has (`http`/`fetch`, `secrets.get`, `integrations.*`, connections; see scripting.md), but not `functions.invoke`, `functions.schedule`, `tasks.*`, mail, short links or counters. `secrets.get` of its own key returns the current value, which is how a script uses a refresh token.

```ts
export async function run(ctx) {
  const form = Object.entries({
    grant_type: "client_credentials",
    client_id: await secrets.get("EXAMPLE_CLIENT_ID"),
    client_secret: await secrets.get("EXAMPLE_CLIENT_SECRET"),
  }).map(([key, value]) => `${key}=${encodeURIComponent(value)}`).join("&");
  const res = await http.post("https://auth.example.com/oauth/token", form, {
    headers: { "content-type": "application/x-www-form-urlencoded" },
  });
  if (res.status >= 300) return { status: res.status, data: `token endpoint answered ${res.status}` };
  return { status: 200, data: res.data.access_token };
}
```

### Schedule
| Shape | Runs |
|---|---|
| `{ "kind": "interval", "every_minutes": 50 }` | every N minutes, 1 to 10080 (7 days) |
| `{ "kind": "cron", "expression": "0 6 * * 1-5", "timezone": "Europe/Berlin" }` | at set times: a 5-field cron expression in an IANA timezone (default `Europe/Berlin`) |
| `{ "kind": "manual" }` | only on create and Run now |

- An invalid cron expression or timezone is `422`.
- A run that comes due while the previous run of the same secret is still going is skipped and not counted. Runs missed while the platform was down are not replayed: an overdue secret runs once, and the next run is computed from then.
- Changing the schedule computes the next run from now. Changing the script doesn't run it: call `fertigai_secrets_run`.
- To stop runs, set the schedule to `manual`. Nothing is disabled automatically.

### No value until the first success
Create runs the script once. If that run fails, the secret is still created, without a value: until a run succeeds, `secrets.get` returns what it returns for a missing secret (`""`), a secret parameter fails as for a missing secret, and a connection field bound to it is unset. After a success, a failed run keeps the last good value.

### Status fields
`fertigai_secrets_list` returns, per dynamic secret: `schedule`, `last_run_at`, `last_status` (`success` or `error`), `last_error`, `failing_since` (set by the first failure after a success or creation, cleared by a success), `next_run_at` (`null` for `manual`), `running_since` (set while a run is in flight), `value_updated_at` (`null` until a run stored a value), and `created_by` and `script_updated_by` (`usr_` ids). They are read-only. The list response also carries `dynamic_secret_count` and `dynamic_secret_limit` next to `data`. After 3 failed runs in a row, the members with the Integrations admin permission get one email, and no further one until a run succeeds again.

### Run now, Test and history
- `fertigai_secrets_run` returns at once with `run_id`; read the outcome with `fertigai_secrets_runs` or `last_status`. It answers `409` while a run of the same secret is still in flight or the secret is being changed (retry), and `429` when rate limited or while the workspace has too many runs in flight.
- `fertigai_secrets_test` runs a draft script and stores nothing: no secret is created, and an existing secret's value, script and status fields stay as they are. Test before you create; pass `secret_id` when testing a change to an existing secret, so `secrets.get` of its own key returns its current value (without it, that read returns missing). The script really runs, so its HTTP calls happen. It returns `{ status, message?, logs, data_length?, data_last_four? }`: `status` is `success` or `error`, and `data` itself never comes back, only its length and, at 16 characters or more, its last 4 characters. A test with `secret_id` also appears in that secret's run history (trigger `test`). It can answer `429` too.
- `fertigai_secrets_get` returns the saved script; read it, edit it, then send it back with `fertigai_secrets_update`. It works while dynamic secrets aren't enabled for the workspace.
- `fertigai_secrets_runs` pages with `cursor` like other list tools. Each run has `id`, `trigger`, `status` (`RUNNING`, `SUCCESS`, `ERROR` or `TIMEOUT`), `message`, `started_at`, `completed_at` and `duration_ms`.
- **Masking**: in every run result (Test, history, `message`, `last_error`, logs), exact occurrences of `data` and of every secret value the run read appear as `[redacted]`. That includes `console.log(await secrets.get("OTHER"))` and a thrown error that quotes a token. A value the script transforms before logging (encoded, split) is not masked, so only give Agents-Edit plus Integrations to people who may read every workspace secret.

### Limits
- At most 25 dynamic secrets per workspace; the next create answers `422` with the limit in the message.
- `data` at most 64 KB; a run at most 30 s; `description` at most 500 characters.
- Every run (create, schedule, Run now, Test) counts as one function run on the usage page; skipped runs don't.

## Secrets a connection keeps
Some connection types come with their own secrets, with a value the platform generates. The workspace keeps them for the connection while it exists.
- They carry `managed_by`: `{ "kind": "connection", "id": "conn_...", "key": "..." }`, naming the connection and the connection type's own key for the secret. Their `key` starts with `managed:`. `managed_by` is `null` or absent on every other secret.
- `fertigai_secrets_list` hides them by default (`managed` omitted or `false`); `managed: true` lists only them. `fertigai_secrets_get` reads one by id.
- They are read-only: `fertigai_secrets_update` and `fertigai_secrets_delete` answer `409` (`managed-by-connection`: the secret changes and goes away only with the connection).
- They go away when the connection is deleted (`fertigai_connections_delete`).

## Rules
- **No read of values**: there is no get-value or reveal tool, by design.
- **Type is fixed**: a static secret can't become dynamic or the other way round; create a new secret.
- **No manual value on a dynamic secret**: `value` on create or update of a dynamic secret is `422`; edit the script or call `fertigai_secrets_run`. Likewise `script` or `schedule` on a static secret is `422`.
- **Description**: optional on both types, at most 500 characters; an empty string clears it.
- **Reserved prefixes**: keys starting with `conn:`, `mcp:` or `managed:` are managed by the platform and cannot be created, updated, or deleted here (you get a 400 or 409 error).
- Deleting a secret that a connection still references is refused with a conflict error; remove the reference first.

## Common mistakes
- Expecting to read a value back: it is impossible; store it elsewhere if you need it.
- Returning an object as `data`: `data` must be a string; `JSON.stringify` it.
- Returning `status: "success"`: `status` is a number; return `200` for success.
- Expecting a script edit to refresh the value: it doesn't run until the next scheduled run or `fertigai_secrets_run`.
- Using a `conn:` or `mcp:` prefix: reserved.

## Permissions
Listing, reading and deleting secrets, a dynamic secret's run history, and static writes need the Integrations admin permission. Creating a dynamic secret, changing its script or schedule, `fertigai_secrets_run` and `fertigai_secrets_test` also need Agents-Edit, because the script can read every workspace secret.
