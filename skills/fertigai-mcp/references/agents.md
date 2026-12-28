# Managing agents (fertigai_agents_*, fertigai_agent_branch_*)

## Overview
An **agent** is a container: a name, status, and display colors, with none of its behavior. All behavior lives on a **branch**: the model, voice, languages, system prompt, welcome message, the conversation **workflow** (a node/edge graph), setting groups (speech, call, post-call analysis, security, guardrails, GDPR), and its function and knowledge-base attachments. Every agent has exactly one active branch (the first is named "Main"); extra branches let you version or A/B a configuration. So "configure an agent" always means "configure a branch".

Shared conventions (ids, pagination, errors, permissions) are in the skill index (SKILL.md). Every tool here also takes an optional `workspace` slug, required only when the connection is org-wide (see SKILL.md / `fertigai_whoami`). The full workflow node and edge model, and the exhaustive setting-group fields, are in `agents-workflow.md` next to this file. Attaching functions, system tools, and knowledge-base items to a branch or a workflow node is in attachments.md.

## Tools
| Tool | Args | Notes |
|---|---|---|
| `fertigai_agents_list` | `search?`, `status?`, `sort?`, `order?`, `cursor?`, `page_size?` | list agents; `status` is `ACTIVE`, `SYNCING`, `INACTIVE` or `ERROR` |
| `fertigai_agents_get` | `id` | returns the agent plus its full `config`, `branches`, and `active_branch_id` |
| `fertigai_agents_create` | `name`, `config?` | creates the agent and a "Main" branch; omit `config` for built-in defaults, which include an English greeting (see Default greeting) |
| `fertigai_agents_rename` | `id`, `name` | renames the container only |
| `fertigai_agents_delete` | `id` | deletes the agent |
| `fertigai_agents_duplicate` | `id`, `name` | copies the agent in this workspace under a new name (see Duplicating an agent) |
| `fertigai_agents_copy_to_workspace` | `id`, `target_workspace_slug`, `name` | copies the agent into another workspace of the same organization (see Copying an agent to another workspace) |
| `fertigai_agents_retry_sync` | `id` | retries a failed sync; returns the agent, now `SYNCING` (see Sync status and retrying) |
| `fertigai_agent_branch_get` | `agent_id`, `branch_id` | one branch, including its config |
| `fertigai_agent_branch_create` | `agent_id`, `name`, `from_branch_id` | fork a branch from an existing one |
| `fertigai_agent_branch_configure` | `agent_id`, `branch_id`, `config?`, `attachments?`, `expected_version?` | the main "configure the agent" tool: sets a branch's config and/or its function and knowledge-base attachments in one call. Each section is optional; send only what you're changing |
| `fertigai_agent_set_active_branch` | `agent_id`, `branch_id` | change which branch is the active one; does not move callers (see Branches) |
| `fertigai_agent_branch_update` | `agent_id`, `branch_id`, `name` | renames a branch; nothing else changes |
| `fertigai_agent_branch_delete` | `agent_id`, `branch_id` | deletes a branch with its config and attachments; irreversible |
| `fertigai_agent_branch_dynamic_sections_get` | `agent_id`, `branch_id` | the branch's dynamic sections in prompt order (see Pre-conversation) |
| `fertigai_agent_branch_dynamic_sections_replace` | `agent_id`, `branch_id`, `sections`, `expected_version?` | full replacement of the section list |
| `fertigai_agent_branch_pre_conversation_functions_get` | `agent_id`, `branch_id` | the branch's pre-conversation functions in run order (see Pre-conversation) |
| `fertigai_agent_branch_pre_conversation_functions_replace` | `agent_id`, `branch_id`, `functions`, `expected_version?` | full replacement of the function list |
| `fertigai_agent_branch_pre_conversation_test` | `agent_id`, `branch_id`, `channel`, `caller_number?`, `entry?` (+ `call_flow_public_id`, `call_flow_node_id` or `source_agent_public_id`, `source_branch_public_id`) | runs the branch's pre-conversation functions once and reports the result |
| `fertigai_agent_branch_post_conversation_functions_get` | `agent_id`, `branch_id` | the branch's post-conversation functions (see Post-conversation) |
| `fertigai_agent_branch_post_conversation_functions_replace` | `agent_id`, `branch_id`, `functions`, `expected_version?` | full replacement of the list |
| `fertigai_prompt_presets_list` | `cursor?`, `page_size?` | reusable prompt texts for chat agents (see Prompt presets) |
| `fertigai_prompt_presets_create` | `name`, `content` | |
| `fertigai_prompt_presets_update` | `id`, `name?`, `content?` | only the fields you send change |
| `fertigai_prompt_presets_delete` | `id` | |

There is no "list branches" tool (branches are embedded in `fertigai_agents_get`) and no `fertigai_agents_update` (config only changes through `fertigai_agent_branch_configure`). The `attachments` section of that same tool is documented in attachments.md.

## The config object (AgentConfig)
The `config` section of `fertigai_agent_branch_configure` (and optionally `fertigai_agents_create`) is an **AgentConfig**. A returned config carries `config.name`, which is the BRANCH name (not the agent's name); it is a read-only echo, ignored on write.

| Field | Type | Notes |
|---|---|---|
| `model` | string | voice model id from the branch engine's list, e.g. `"gpt-6-luna"` (see Voice models) |
| `voice_id` | string | voice id for this branch |
| `languages` | string[] | BCP-47 codes, e.g. `["en","de"]` |
| `system_prompt` | string | system instruction; supports `{{ variable }}` tokens |
| `welcome_message` | string | first spoken line; `""` for none (see Default greeting) |
| `eagerness` | string | `eager` \| `normal` \| `patient` |
| `spelling_patience` | string | `auto` \| `off` |
| `dynamic_variables` | array | declared variables (see below) |
| `workflow` | object | the conversation node/edge graph (see `agents-workflow.md`) |
| `speech` | object | voice tuning: `stability`, `similarity`, `tts_model`, `ambient_sound` (`speed` has no effect on the current voice models) |
| `call` | object | `max_duration` (sec), `silence_timeout` (sec), `echo_cancellation` (bool) |
| `post_call_analysis` | object | classification categories, extracted variables, summary, `actions_enabled` (read-only, see Post-conversation) |
| `security` | object | `rate_limit_per_minute` |
| `guardrails` | object | `focus`, `manipulation`, `content` (+ 7 content categories), `custom` rules |
| `gdpr` | object | `consent_required` (stored but currently has no effect, so don't rely on it), `anonymization` (master switch, number options, per-entity allow list), `data_retention_days`, `recording_enabled` (off for a new agent; see Call recording) |

Nested groups are optional; omit one to keep backend defaults. The exact sub-fields, defaults, and enums for every group are in `agents-workflow.md`.

## Default greeting
An agent created without a `config` has `languages: ["en"]` and this `welcome_message`, so it speaks first:

> Hello! I'm an AI assistant. Our privacy policy explains how we use your data. How can I help you today?

An empty `welcome_message` in a `config` you pass stays empty. The greeting is plain text that does not follow the agent's settings, so edit it yourself:
- when you change the agent's language, rewrite the greeting in that language;
- when you switch recording on, tell callers: replace the privacy policy sentence with "This call is recorded. See our privacy policy for details."

## Call recording
A new agent does not record calls, and neither does a duplicate or a copy in another workspace. Switch recording on (`gdpr.recording_enabled: true`, or a retention raised from 0 days while it is on) only when the user asks for it.

Recording starts once the greeting has finished, or with the call when the branch's `agent_engine` is `AGENT_ENGINE_V1` or its `welcome_message` is empty. Everyone on the call has to know by then, ideally from the greeting itself, and their consent is needed where the law requires it. Tell the user so when you switch it on.

A save (create or configure) that records without a `welcome_message` answers with `warnings`: pass them on to the user.

## Voice models
`config.model` (and a `subagent` node's `model` override, see `agents-workflow.md`) is the language model a voice agent runs. Which ids a branch takes depends on its engine: `fertigai_agents_get` shows `agent_engine` on every branch, `AGENT_ENGINE_V1` or `AGENT_ENGINE_V2` (treat any other value as V1). No tool changes the engine or lists voice models, so these are the valid ids:

| Model | `AGENT_ENGINE_V1` | `AGENT_ENGINE_V2` |
|---|---|---|
| `gpt-5.4` | opt-in | opt-in |
| `gpt-5.4-mini` | default | default |
| `gpt-5.4-nano` | default | - |
| `gpt-5.5` | opt-in | opt-in |
| `gpt-5.6-sol` | opt-in | opt-in |
| `gpt-5.6-terra` | opt-in | opt-in |
| `gpt-5.6-luna` | default | default |
| `gpt-6-astra` | opt-in | - |
| `gpt-6-sol` | opt-in | - |
| `gpt-6-luna` | default | default |
| `claude-haiku-4-5` | opt-in | - |
| `claude-sonnet-5` | opt-in | - |
| `claude-opus-5-5` | opt-in | - |
| `gemini-3.5-flash` | opt-in | opt-in |
| `gemini-3.5-flash-lite` | opt-in | opt-in |
| `gemini-3.8-flash` | opt-in | opt-in |
| `gpt-5.2` | - | opt-in |
| `gemini-3.1-flash-lite` | - | opt-in |
| `gemma-4-31b-it` | - | default |

- `default`: available in every workspace unless it is turned off for the workspace. `opt-in`: available once it is enabled for the workspace. `-`: not offered on that engine.
- `fertigai_agent_branch_configure` checks `config.model`: one the branch's engine doesn't offer fails with `422` `model "<id>" is not available for this agent's engine`, and one that is not enabled for the workspace with `422` `model "<id>" is not available in this workspace`. A model the branch already has is not checked against the workspace again; on `AGENT_ENGINE_V2` a stored model that is not on the list must still be changed on the next save.
- `fertigai_agents_create` with a `config` and a `subagent` node's `model` override are not checked, so pick their ids from this table yourself: an id off the list runs the default below.
- A branch whose stored model is not on its engine's list (an older one) runs `gpt-6-luna`, the default of both engines.
- Chat models (`fertigai_chat_models_list`, workspace-admin.md) are a separate list for chat agents; never put their ids in a voice agent's `model`.

## Dynamic variables
`dynamic_variables` is an array of `{ name, default_value?, source? }`. `name` must match `^[a-zA-Z_][a-zA-Z0-9_]*$`, a shape the backend enforces on function output assignment targets and on the variables an attachment creates (see attachments.md). Declared names are unique regardless of case and the `system__` prefix is reserved in every casing, so `city` beside `City`, the same name twice, or a name like `SYSTEM__x` or `System__x` is a `422` on every write that carries the list (branch config update, configure, create with a config). Reference a variable anywhere in config strings, prompts, and welcome messages with `{{ name }}`. References are case-sensitive and are never corrected for you, so write the declared spelling exactly: `{{ City }}` does not resolve to a declared `city`. Workflow expression edges and Update Context nodes may only reference a **declared** variable, or the save is rejected; a transfer `dynamicVariable` naming `City` instead of `city` saves without complaint and resolves empty at call time, and a `DynamicVariable` parameter source naming `City` beside a declared `city` never creates `City`: configure stores that attachment as stale until it uses the declared spelling, and a single attachment write or a `usage_fixes` entry answers `422` (see attachments.md). Function outputs can also be written back into a variable (see attachments.md).

At call time the platform always supplies `caller_id` and `called_id` (the caller's and the called number) as conversation variables, even when undeclared; to reference one in an expression edge or Update Context node, declare it like any other variable.

## The reliable edit pattern (important)
Both the `config` section and each `attachments` section of `fertigai_agent_branch_configure` REPLACE their whole domain and run strict validation (the config especially on the workflow graph: exactly one Start Agent and one First Message node, the fixed First Message to Start Agent edge, no dangling or self edges, an incoming edge on every node except First Message, terminal nodes with no outgoing edges, function nodes with exactly one attached function, and every referenced variable declared, see `agents-workflow.md`). Because each section is a full replace, a section you send without reading it first is overwritten with only what you put in it, so hand-building config or attachments from scratch will wipe existing state and almost certainly fail validation.

To edit a branch, ALWAYS read both its config and its attachments first, then send them back together:
1. `fertigai_agent_branch_get { agent_id, branch_id }` to read the current `config` and `branch_version`. Read this before anything else of the branch. `fertigai_agents_get { id }` names the `active_branch_id`; the `config` and `branch_version` it returns are the active branch's, never another one's.
2. `fertigai_agent_attachments_get { agent_id, branch_id }` to read the current `attachments` (functions and knowledge bases, see attachments.md).
3. Modify only what you need in each object.
4. Send both back in one call, with the `branch_version` from step 1: `fertigai_agent_branch_configure { agent_id, branch_id, config, attachments, expected_version }`.

`expected_version` keeps you from overwriting somebody else's save: if the branch was saved since you read it, the call is refused with `409` and nothing is stored. Then read the branch again, redo your change on what you read, and send it with the new version. Every save of a branch raises its version by one, so add one after each save of your own instead of reading again. The three tools that replace a branch's dynamic sections, pre-conversation functions or post-conversation functions take it too: call `fertigai_agent_branch_get` first, then read the list. Without it the save goes through whatever has changed.

Reading and re-sending both is the safe default: it stops a config edit from silently dropping the branch's attachments (and an attachments edit from dropping config), and it is required whenever the workflow has a `function` node, since that node needs its attachment in the same call or the call is rejected. The two sections are technically independent, so you may send just one when you are certain the other is untouched, but when in doubt read and send both.

## Branches
- Agent create seeds one active branch named "Main".
- `fertigai_agent_branch_create { agent_id, name, from_branch_id }` forks a branch: it copies the engine, the entire config (model, prompt, the whole workflow graph, variables, and every setting group) plus classification categories, extracted variables, and attachments (function attachments, pre- and post-conversation functions, knowledge bases). The new branch is created inactive and records calls if its source does. A source branch with post-conversation functions also needs Conversations-View and Integrations.
- A new branch always starts as a copy: `from_branch_id` is required.
- `fertigai_agent_set_active_branch` changes which branch is the active one. It does **not** move callers: phone numbers, call flows and agent transfers (`agent_transfer` nodes and `transfer_to_agent` targets) each name a branch and keep using it. The active branch is used where only the agent is named: SIP trunk test calls, and a live-call `TRANSFER` to the agent, which takes effect at once. `fertigai_agents_get` returns it, and duplicate and copy start from it.
- To move callers to another branch, point what they come in on at it:
  - a phone number: `fertigai_agent_branch_phone_numbers_detach` from the old branch, then `fertigai_agent_branch_phone_numbers_attach` to the new one. Calls in between are not answered, so run the two back to back (`fertigai_agent_phone_numbers_list` shows the branch each number is on);
  - a call flow: set `branchId` in its `voice_agent` node with `fertigai_call_flows_update` (`fertigai_agent_call_flows_list` lists the agent's flows);
  - an agent transfer: set the new branch as its target in the branch that hands over (`fertigai_agent_branch_configure`).
- `fertigai_agent_branch_update` renames a branch. To change its config, use `fertigai_agent_branch_configure`.
- `fertigai_agent_branch_delete` deletes a branch for good. The active branch cannot be deleted (`409`): make another branch active first. Renaming and deleting need Agents-Edit.
- Deleting a branch that a phone number, a call flow (a disabled one too) or a telephony group's fallback uses is refused with `409`, naming the first one: detach the number (`fertigai_agent_branch_phone_numbers_detach`), point the call flow's `voice_agent` node elsewhere (`fertigai_call_flows_update`) or change the group's fallback, then delete again. Without Telephony-View the answer doesn't name it. Past conversations don't block deleting.
- Deleting an agent, or a branch, that an `agent_transfer` node or a `transfer_to_agent` target on another branch points at is refused with `409`, naming the agent that holds the reference (and the node, for a node); change or remove the node or the target first. References held by the branch being deleted, or by the agent being deleted, do not count.
- Editing config never changes the agent's name (use `fertigai_agents_rename`).

## Sync status and retrying
Every config change is synced to the voice engine in the background, so an agent's `status` is one of:
- `SYNCING`: a sync is running.
- `ACTIVE` or `INACTIVE`: no sync is running and none failed.
- `ERROR`: the last sync failed.

While the status is `ERROR`, `fertigai_agents_get` and `fertigai_agents_list` usually return an `agent_sync` object with the newest failure across all branches:
- `reason`: `REJECTED` (the voice engine refused the configuration), `UNAVAILABLE` (the voice engine was unreachable, timed out, rate-limited or failed on its side; retrying may succeed) or `UNKNOWN`.
- `http_status`: the status the voice engine refused the configuration with; set only for `REJECTED`.
- `completed_at`: when the sync failed (RFC 3339), if known.

`agent_sync` is absent in every other status, and can be absent on `ERROR` too; treat a missing one like `UNKNOWN`. To recover:
1. On `REJECTED`, fix the configuration first with `fertigai_agent_branch_configure`: retrying the same configuration fails again. On `UNAVAILABLE` or `UNKNOWN`, go straight to step 2.
2. `fertigai_agents_retry_sync { id }` restarts the sync of every branch of the agent and returns the agent, now `SYNCING`. It is safe to repeat, but the sync is not instant.
3. Poll `fertigai_agents_get { id }` every few seconds until `status` leaves `SYNCING`. `ERROR` again means the retry failed too; read `agent_sync` again. An `UNKNOWN` failure that survives a retry is not one you can fix from here: contact support.

`fertigai_agents_list { status: "ERROR" }` finds every agent whose sync failed. Retrying needs Agents-Edit.

## Pre-conversation
Before an inbound call or a chat starts, a branch can run **pre-conversation functions**. Their output can fill or switch **dynamic sections**, set declared variables, set the first message, replace the system prompt, or reject the call. All of them share a 5 second budget per conversation. Dynamic sections are titled blocks appended to the bottom of the system prompt; without a function changing it, a section renders with its default content and state.

Pre-conversation is enabled per workspace by your organization's managers. While it is off, every tool here fails with `404: pre-conversation isn't enabled for this workspace.` Don't retry: tell the user it isn't enabled and that your organization's managers can enable it.

**Functions.** A pre-conversation function is a function of type `pre_conversation` (see functions.md) that the branch runs before the conversation; a function of another type is refused with a `422` (`<fn_...> is a <type> function; this needs a pre_conversation function`). `fertigai_agent_branch_pre_conversation_functions_get` returns `[{ id, function_id, name, run_inbound, run_chat, position, also_tool, connection_bindings }]` in run order; `also_tool` is true when the same function is also attached to the branch or agent as a tool, and `connection_bindings` lists the connection bound to each of the function's connection roles. `fertigai_agent_branch_pre_conversation_functions_replace` is a **full replacement**, not a patch: read the list, edit it (add, remove, reorder: the list order is the run order), and send the whole list back as `functions`. Each entry needs `function_id`, `run_inbound` (run before inbound calls) and `run_chat` (run before chats); you can send the entries as you read them, the other fields but `connection_bindings` (see Connections) are ignored. A function you leave out is detached as a pre-conversation function (a tool attachment of the same function stays), an empty list detaches them all, and an entry with both flags false never runs. More than 20 functions, a function listed twice, or one not in the workspace is a `422`. Needs Agents-Edit and Integrations, also for an empty list.

**Connections.** An entry can carry `connection_bindings`: `[{ "role": "<role>", "connection_public_id": "conn_..." }]`, one per connection role the function declares (functions.md). The function's script reads them as `ctx.connections[role]` and can name them by role in integration preset calls (scripting.md). They are checked like the bindings of any other attachment, and a binding that doesn't fit is a `422`: `connection_required:<type>` (a required role left unbound; `<type>` is the role's connection type), `connection_not_allowed:<role>` (a role the function doesn't declare), `connection_type_mismatch:<got>:<want>` (a connection of another type), or a connection that is not in the workspace or not connected. Leave the field out of an entry to keep its stored bindings; bindings sent back as you read them are checked again, so a bound connection that has since been disconnected refuses the whole call. To change only the order or the flags, drop `connection_bindings` from the entries you send back. Send an empty list to remove them, which only works while the function declares no required role.
```
fertigai_agent_branch_pre_conversation_functions_replace {
  "agent_id": "agt_...", "branch_id": "br_...",
  "functions": [
    { "function_id": "fn_...", "run_inbound": true, "run_chat": true,
      "connection_bindings": [{ "role": "default", "connection_public_id": "conn_..." }] }
  ]
}
```

**Dynamic sections.** `fertigai_agent_branch_dynamic_sections_get` returns `[{ id, key, title, default_content, default_enabled, position }]` in prompt order. A function addresses a section by its `key`, which is derived from the title when the section is created and never changes. `fertigai_agent_branch_dynamic_sections_replace` is a **full replacement**, not a patch:
1. Read the list with `fertigai_agent_branch_dynamic_sections_get`.
2. Edit it: change entries, add entries without an `id`, reorder (the list order is the prompt order), or remove entries.
3. Send the whole list back as `sections`. You can send the entries as you read them; `key` and `position` are ignored.

An entry with an `id` keeps that section and its `key`; an entry without one creates a section; a section you leave out is **deleted**, and an empty list deletes them all. `title` (1 to 120 characters), `default_content` (at most 4,000 characters) and `default_enabled` are required on every entry. More than 20 sections, a value out of bounds, or an `id` listed twice or not of this branch is a `422`. Saving sections syncs the branch like a config change, so the agent's status passes through `SYNCING` (see Sync status and retrying). Needs Agents-Edit.

**Test.** `fertigai_agent_branch_pre_conversation_test { agent_id, branch_id, channel, caller_number? }` runs the branch's saved pre-conversation functions for `channel` (`voice` or `chat`); `caller_number` is a sample caller for a voice test (at most 32 characters, `+` and digits). `entry` sets what starts the run, so you can test the functions as each start would see it:
  - `direct` (the default when you omit it): the conversation reaches the branch directly;
  - `call_flow`: a call flow connects the branch. Pass `call_flow_public_id` (`cfl_...`, from `fertigai_call_flows_list`) and `call_flow_node_id`, the `id` of that flow's agent node whose branch is this one (from the flow's `graph` in `fertigai_call_flows_get`);
  - `handover`: another agent hands the conversation over. Pass `source_agent_public_id` and `source_branch_public_id`, the agent and branch of this workspace handing over.

  Any other `entry`, an unknown flow, a node that is not an agent node of that flow connecting this branch, or a source agent and branch that don't belong together in this workspace is a `422`. The result's `entry` names the start that ran.

It returns:
  - `outcome`: `ready`, `partial`, `rejected` (with `reject_reason`) or `failed`, and the total `duration_ms`;
  - `functions`: each function's `function_id`, `name`, `status` (`ok`, `error`, `timeout`, `skipped`, `rejected`, or `not_run` when it is off for the channel), `duration_ms`, a short `error` kind, and what it `wrote` (section keys, variables, first message, system prompt);
  - the resulting `variables` (`name`, `value`, `source`: `function`, `default` or `system`), `sections` (`key`, `title`, `enabled`, `chars` of the final content, `source`: `function` or `default`) and `first_message` (`text`, `source`: `function`, `branch` or `preset`); a `function` source comes with its `function_id`;
  - `prompt_replaced`: true when a function replaced the system prompt;
  - `budget_ms`, and the final rendered `prompt` (absent when the call was rejected).

- The functions run for real, so their side effects happen (mails sent, records written). Nothing is saved to the branch and the run does not count as usage.
- At most 10 tests a minute per user or API key. Past that, or while the workspace is busy or its functions keep failing, it answers `429`.
- Needs Agents-Edit and Integrations.

## Post-conversation
After a conversation ends and post-call analysis (summary, classification, extracted variables) has run, a branch runs its **post-conversation functions**: once per conversation, all at the same time, in no order. Each is a function of type `post_conversation` or a `post_conversation` integration preset (integrations.md); its `ctx` is the finished conversation (functions.md). This replaces the retired post-call actions. Post-conversation functions run whenever the list is not empty: `post_call_analysis.actions_enabled` is read-only and only reports that, and a value you send is ignored.

`fertigai_agent_branch_post_conversation_functions_get` returns `[{ id, function_id, integration_key, name, label, parameter_values, connection_bindings, is_stale, stale_reason }]`: `id` is the attachment (`afn_...`), and exactly one of `function_id` and `integration_key` is set. Needs Agents-View.

`fertigai_agent_branch_post_conversation_functions_replace` is a **full replacement**, not a patch: read the list, edit it, and send the whole list back as `functions`.
- Every entry carries exactly one of `function_id` (`fn_...`) and `integration_key`, also an entry with an `id` (send it as you read it). An entry with an `id` updates that attachment and cannot change its function or preset; an entry without one attaches a new one. An attachment you leave out is detached, and an empty list detaches them all. You can send the entries as you read them; `name`, `is_stale` and `stale_reason` are ignored.
- `parameter_values` take only a `Static` or a `Secret` source (attachments.md): no model fills them, and the conversation's dynamic variables are not resolved after the call. The script reads the conversation from `ctx` instead.
- `connection_bindings` is `[{ "role", "connection_public_id" }]`, one per role the function or preset declares; every required role must be bound. `label` (at most 80 characters) names an integration attachment.
- More than 20 entries, an unknown or repeated `id`, a function or preset that is not `post_conversation`, another value source, an unknown secret, or an unbound required role is a `422`; an unknown agent, branch or preset is a `404`. Needs Agents-Edit, Conversations-View and Integrations, also for an empty list.

```
fertigai_agent_branch_post_conversation_functions_replace {
  "agent_id": "agt_...", "branch_id": "abr_...",
  "functions": [
    { "id": "afn_...", "function_id": "fn_...", "parameter_values": { "team": { "source": { "Static": { "value": "sales" } } } } },
    { "integration_key": "zendesk_create_ticket_post", "label": "Support desk",
      "parameter_values": { "subject": { "source": { "Static": { "value": "Call follow-up" } } } },
      "connection_bindings": [ { "role": "default", "connection_public_id": "conn_..." } ] }
  ]
}
```
Test a post-conversation function before attaching it with `fertigai_functions_test` and a `conversation_public_id` (functions.md). Its runs are in the function's run history, and `fertigai_conversations_script_runs` lists one conversation's runs (conversations.md).

## Duplicating an agent
`fertigai_agents_duplicate { id, name }` copies an agent within the same workspace. The copy gets one active branch, "Main", made from the source's active branch: its config, variables, classification categories, and its function (tool, pre- and post-conversation) and knowledge-base attachments (new function keys are created for the copied function attachments). Other branches, phone numbers and conversations are not copied. A source without an active branch gives `404`. Needs Agents-Edit; a source branch with post-conversation functions also needs Conversations-View and Integrations.

## Copying an agent to another workspace
`fertigai_agents_copy_to_workspace { id, target_workspace_slug, name, workspace }` copies an agent into another workspace of the same organization.
- `id`: the source agent (`agt_...`).
- `target_workspace_slug`: the workspace to copy into. It must be another workspace in the same organization.
- `name`: the name of the copy.
- `workspace`: the slug of the source workspace, as for every tool on an org-wide connection.

Who may call it: only a signed-in user over an org-wide connection, with Agents-Edit in both the source and the target workspace, plus Integrations in the target when the copy creates functions or attaches pre- or post-conversation functions, and Conversations-View in the target when it attaches post-conversation functions. A workspace API key (`wsk_...`) or a per-workspace connection gets `404`.

What the copy gets:
- One active branch, "Main", made from the source's active branch.
- Its functions and knowledge-base items are reused in the target when an identical one already exists there; otherwise they are cloned into the target.
- Functions of a remote MCP server map to the target's own MCP server with the same slug.

What is not copied:
- Parameter values that come from a secret, and connection bindings. Those attachments land stale in the target until you bind them again there.
- Other branches, phone numbers and conversations.

The result is the new agent in the target workspace; its `id` belongs to the target. Errors:
- `404` for a workspace API key or a per-workspace connection, for a missing source agent, or for a target workspace that does not exist or is in another organization.
- `403` without Agents-Edit in the source or the target, or without the Integrations or Conversations-View the copy needs in the target (see above).
- `409` when the target lacks an MCP server or MCP tool the agent uses. The error text names each one, and nothing is written. Create or sync that server in the target first.
- `422` for an empty `name` or `target_workspace_slug`, or when the target is the source workspace.

## Prompt presets
A prompt preset is a named, reusable prompt text for chat agents, shared across the workspace. These tools need the Chat product.
- `name` is 1 to 120 characters and unique in the workspace (a taken name is a `409`); `content` is 1 to 20000 characters. Values outside those limits are a `422`.
- `fertigai_prompt_presets_list` returns full presets, newest first; there is no separate get tool.
- `fertigai_prompt_presets_update` changes only the fields you send; an empty `name` or `content` is a `422`.
- Only the preset's creator, a workspace owner or admin, or a Workspace Manager may update or delete it; anyone else gets `403`.

## Example: create then configure
Create the agent (this seeds an active branch named "Main", with the default greeting):
```
fertigai_agents_create { "name": "Support Bot" }
```
Read the branch's current config (which carries `active_branch_id`) and its current attachments:
```
fertigai_agents_get { "id": "agt_..." }
fertigai_agent_attachments_get { "agent_id": "agt_...", "branch_id": "<active_branch_id>" }
```
Edit the returned `config` (set `model`, `voice_id`, `languages`, a `welcome_message` in that language, `system_prompt`, tweak `workflow` nodes, and so on) and the returned `attachments` (attach functions or knowledge bases, see attachments.md), then send both back in one call:
```
fertigai_agent_branch_configure {
  "agent_id": "agt_...", "branch_id": "<active_branch_id>",
  "config": <edited config>, "attachments": <edited attachments>
}
```

## Common mistakes
- Trying to change config via `fertigai_agents_rename` or a nonexistent `fertigai_agents_update`: config only changes through `fertigai_agent_branch_configure`.
- Building a `config` or `workflow` from scratch and hitting a `422` validation error: start from `get` and edit; the workflow has many structural rules (see `agents-workflow.md`).
- Referencing an undeclared variable in an expression edge or Update Context node: declare it in `dynamic_variables` first. A reference that differs only by case from a declared name counts as undeclared.
- Declaring two names that differ only by case (`city` and `City`), or any `system__`-prefixed name whatever its casing: each is a `422`.
- Referencing a variable from memory that you did not declare in this call: the stored spelling is what a reference must match, and function output variables are auto-created and never appear in the config you sent, so read them back with `fertigai_agent_branch_get` first.
- Adding a `function` node to the workflow without also sending its attachment in the same `fertigai_agent_branch_configure` call: the call is rejected (see attachments.md).
- Sending `gdpr.anonymization` without its `entities` list: the list you send is taken literally, so `{ "enabled": true }` on its own anonymizes NO entity. Read the config, edit the object, send it back whole (see `agents-workflow.md`).
- Confusing `agent_id` and `branch_id`: both are separate arguments on the branch tools.
- Expecting `fertigai_agent_branch_update` to change config: it only renames.
- Deleting the active branch: switch the active branch first.
- A `403` even though the key has Agents-Edit: the workspace also needs the agents product enabled for these tools.

Writes to `config` need Agents-Edit and the agents product; writes to `attachments` need Agents-Edit too (see attachments.md).
