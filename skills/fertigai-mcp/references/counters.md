# Counters (fertigai_counters_*, fertigai_counter_*, fertigai_conversations_counters, fertigai_calls_counters)

## Overview
A counter is an append-only count of a business event the workspace cares about, such as "lead qualified", "appointment booked" or "reached the voicemail branch". You define counters here; scripts (`counters.increment`, see scripting.md) and the `counter` node of a telephony call flow (see telephony.md) increment them; analytics reads their values (`fertigai_analytics_get` with `metric: "counters"`, see analytics.md). There is no tool that increments a counter.

The counter tools are in the `counters` toolset (`?toolsets=counters`); the `counters` metric is in `analytics`. Shared conventions (ids, errors, permissions) are in the skill index (SKILL.md). Every tool also takes an optional `workspace` slug, required only when the connection is org-wide (see SKILL.md / `fertigai_whoami`).

Counters are enabled per workspace. While they are off, every counter tool and the `counters` metric answer `404: counters aren't enabled for this workspace.` (a tool that takes an id says `404: no such counter, or counters aren't enabled for this workspace.`). Your organization's managers enable them; retrying won't help.

## Tools
| Tool | Args | Returns |
|---|---|---|
| `fertigai_counters_list` | `cursor?`, `page_size?` | the workspace's counters, newest first, archived ones included |
| `fertigai_counters_get` | `id` | one counter |
| `fertigai_counters_create` | `name`, `description?`, `retention_days?` | the new counter |
| `fertigai_counters_update` | `id`, `name?`, `description?`, `retention_days?` | the counter; absent fields stay |
| `fertigai_counters_archive` | `id` | the archived counter |
| `fertigai_counter_increments_list` | `id`, `cursor?`, `page_size?` | the counter's increments, newest first |
| `fertigai_counter_usages` | `id` | the call flows with a `counter` node on it |
| `fertigai_conversations_counters` | `id` (`conv_`) | the increments a conversation's scripts made, oldest first (at most 1000) |
| `fertigai_calls_counters` | `id` (`tc_`) | the increments a phone call's flow made, oldest first (at most 1000) |

## A counter
| Field | |
|---|---|
| `id` | `ctr_...` |
| `key` | what scripts pass to `counters.increment`. Derived from the name at creation: lowercase letters, digits and `_`, at most 64 characters (`"Lead qualified"` becomes `lead_qualified`). Unique in the workspace among all counters, archived ones included, and never changed. |
| `name` | 1 to 100 characters; can be changed. |
| `description` | at most 500 characters; default empty. |
| `retention_days` | 1 to 365, default 365: increments older than this are deleted. |
| `status` | `ACTIVE` or `ARCHIVED` |
| `created_at`, `updated_at`, `archived_at` | `archived_at` is set once archived. |

- **Create**: a name with no letter or digit is `422`. `409` when the derived key is already taken (by any counter, archived ones included: pick another name) or the workspace already has 100 active counters (archived ones don't count).
- **Update**: changes `name`, `description` and `retention_days`, also of an archived counter. The key never changes, so scripts keep working after a rename, and call-flow nodes reference the id. Shortening `retention_days` deletes the increments older than the new retention within the hour; lengthening it never brings deleted increments back.
- **Retention**: increments are deleted about an hour after they pass the counter's retention, archived counters included. A range that reaches further back shows partial values.

## Archiving
Archiving is the only way to remove a counter, and it cannot be undone (`409` when it is already archived). An archived counter:
- takes no more increments: `counters.increment` of its key throws like an unknown key, and a call-flow `counter` node on it is skipped while the call goes on;
- is left out of the `counters` metric unless you name it in `counter_id`;
- keeps its history, readable with `fertigai_counters_get`, `fertigai_counter_increments_list` and the metric (by id) until it ages out of the retention;
- keeps its key for good: a new counter can never take it.

A call flow with a `counter` node on an archived counter can no longer be saved (`422` on `graph.nodes[i].data.counterId`), so check `fertigai_counter_usages` before archiving, and move those nodes to another counter or remove them.

## Increments
Each increment is one row: `amount` (1 to 1,000,000), `occurred_at`, `source` (`SCRIPT` or `CALL_FLOW_NODE`), `conversation_id` (`conv_`, when known), `call_id` (`tc_`, for `CALL_FLOW_NODE`), and the counter's `counter_id`, `counter_key` and `counter_name`.
- A script increment carries the run's conversation and agent, when it has them. A post-conversation function also carries the branch; a tool, pre-conversation or general function carries none, so the analytics `branch_id` filter never matches it.
- A call-flow node increment carries the phone call, and no agent or branch, because the flow runs before any agent.
- Every executed increment counts: a script that is run again, a function test run, or a call that passes a node twice counts again.

## Usages
`fertigai_counter_usages` lists the call flows (disabled ones included) that hold a `counter` node on the counter: `id` (`cfl_`), `name`, `enabled`, and `nodes`, one per such node with its `node_id` and `entered_from` (the `node_type` and `exit` of each edge into it). Scripts that call `counters.increment` are not listed. It also needs the Telephony-View permission.

## Values
Read totals with `fertigai_analytics_get`:
```
fertigai_analytics_get { "metric": "counters", "date_from": "2026-11-01", "date_to": "2026-12-01" }
fertigai_analytics_get { "metric": "counters", "counter_id": ["ctr_..."], "agent_id": "agt_..." }
```
Each entry has `counter_id`, `key`, `name`, `description`, `retention_days`, `total`, `previous_total` and a daily UTC `series`; analytics.md has the details.

## Example: count booked appointments
1. `fertigai_counters_create { "name": "Appointment booked", "description": "A booking tool call succeeded" }` returns `key: "appointment_booked"`.
2. In the booking function's script, after the booking succeeds: `await counters.increment("appointment_booked")` (scripting.md).
3. Later: `fertigai_analytics_get { "metric": "counters", "counter_id": ["ctr_..."] }`.

## Common mistakes
- Looking for a tool to increment a counter: there is none; only scripts and call-flow `counter` nodes increment.
- Passing the counter's `name` or `id` to `counters.increment`: scripts use the `key`. A call-flow node uses the `id` (`counterId`).
- Archiving to "reset" a counter: archiving is final and the key stays taken. There is no reset; read a range instead.
- Expecting `branch_id` to match increments from tool, pre-conversation or general functions: they carry no branch.

## Permissions
Listing and reading counters, their increments and their values need the Conversations-View permission; `fertigai_counter_usages` also needs Telephony-View. Creating, updating and archiving need Agents-Edit.
