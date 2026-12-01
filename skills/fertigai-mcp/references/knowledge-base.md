# Knowledge base (fertigai_knowledge_base_*)

## Overview
The **knowledge base** is the workspace's library of documents that agents read during a conversation. It is a tree of **items** (`kbi_...`): each item has a `type`, either `FOLDER` or `FILE`. Folders only organise; files hold the content. A branch uses a folder or a file once it is attached to the branch or to one of its workflow nodes (see "Attaching to a branch" below). A **dynamic folder** is a root folder whose contents a script produces on a schedule, instead of uploads (see "Dynamic folders" below).

Shared conventions (ids, pagination, errors) are in the skill index (SKILL.md). Every tool here also takes an optional `workspace` slug, required only when the connection is org-wide (see SKILL.md / `fertigai_whoami`).

**Permissions**: reading items and the storage usage needs Agents-View. Every write (folders, uploads, rename, move, delete) needs Agents-Edit. A dynamic folder's script can read every workspace secret, so creating one, changing its script or schedule, testing a script and running a sync also need Integrations, and reading its script, schedule and run history needs Integrations.

## Tools
| Tool | Args | Notes |
|---|---|---|
| `fertigai_knowledge_base_list` | `parent_id?`, `search?`, `cursor?`, `page_size?` | without `parent_id`: every item, at all levels |
| `fertigai_knowledge_base_items_get` | `id` | one item |
| `fertigai_knowledge_base_folders_create` | `name`, `parent_id?`; dynamic: `dynamic: true`, `script`, `schedule` | returns the new folder; a dynamic one syncs right away |
| `fertigai_knowledge_base_files_create` | `name`, `file_name`, `content_text?` or `content_base64?`, `content_type?`, `parent_id?` | upload, at most 5 MB |
| `fertigai_knowledge_base_items_rename` | `id`, `name` | folder or file |
| `fertigai_knowledge_base_items_move` | `id`, `parent_id?` | omit `parent_id` to move to the root |
| `fertigai_knowledge_base_items_delete` | `id` | permanent, see below |
| `fertigai_knowledge_base_usage` | | storage used and the limits |
| `fertigai_knowledge_base_sync_get` | `id` | dynamic only: the `script` and `schedule` |
| `fertigai_knowledge_base_sync_update` | `id`, `script?`, `schedule?` | dynamic only: edit them |
| `fertigai_knowledge_base_sync_test` | `script`, `item_id?` | dry run: the tree and the diff, nothing stored |
| `fertigai_knowledge_base_sync_run` | `id`, `confirm_mass_delete?` | dynamic only: Run now |
| `fertigai_knowledge_base_sync_runs` | `id`, `cursor?`, `page_size?` | dynamic only: run history, newest first |

Knowledge base files cannot be downloaded over MCP: open them in the portal.

## Items
Every item, as list and create return it:

| Field | Notes |
|---|---|
| `id` | `kbi_...` |
| `name` | display name |
| `type` | `FOLDER` or `FILE` |
| `parent_id` | the folder it sits in; `null` at the root |
| `file_format`, `file_size` | files only: the format (from the file name's extension; `htm` is stored as `html` and `markdown` as `md`) and the size in bytes |
| `index_status` | files only: `NOT_INDEXED`, `INDEXING`, `INDEXED` or `FAILED` |
| `index_error_code`, `index_error_message` | why indexing `FAILED` |
| `dynamic` | `true` on a dynamic folder, `false` on everything else |
| `read_only` | `true` on every item inside a dynamic folder |
| `last_status`, `last_run_at` | dynamic folders only: the last sync's outcome (`success`, `success_with_warnings` or `error`) and time |
| `schedule`, `last_error`, `failing_since`, `next_run_at` | dynamic folders only: the schedule, the last failed sync's error, when the current run of failures began, and the next scheduled sync (`null` for `manual`). All four are `null` without the Integrations permission |
| `created_at`, `updated_at` | timestamps |

A new or renamed file is indexed in the background: `index_status` moves from `INDEXING` to `INDEXED` (or `FAILED`). List the item again to follow it.

## Listing
- **Without `parent_id`**, the list returns every item of the workspace, folders and files at every level, not only the root. Build the tree from each item's `parent_id`.
- **With `parent_id`** (a folder's `kbi_...` id), the list returns only that folder's direct children.
- `search` is a case-insensitive substring match on the name.
- The list is paginated (`cursor`, `page_size` 1 to 100, default 20).

## Folders
`fertigai_knowledge_base_folders_create { name, parent_id? }` creates a folder at the root, or inside `parent_id`.
- `name`: 1 to 255 bytes after trimming. The same rule applies to file names and renames.
- `parent_id` must be an existing folder: an unknown id is a `404` (`parent folder not found`), and a file id is a `400` (`parent must be a folder`). Uploads and moves follow the same rule.
- A folder inside a dynamic folder is a `409`: its contents are read-only.

## Uploading a file
`fertigai_knowledge_base_files_create` uploads one file, at the root or into the folder `parent_id`.

| Arg | Notes |
|---|---|
| `name` | display name, 1 to 255 bytes after trimming |
| `file_name` | the file name with its extension. The extension sets the format |
| `content_text` | the file's text (UTF-8), uploaded as its bytes. Use it for `txt`, `md`, `markdown`, `html` and `htm` |
| `content_base64` | the file, base64-encoded (standard alphabet). Use it for binary formats: `pdf`, `docx`, `epub` |
| `content_type` | optional MIME type (default `application/octet-stream`). Informational only: the format always comes from `file_name` |
| `parent_id` | optional folder to upload into |

- Send **exactly one** of `content_text` and `content_base64`. Both, or neither, is refused before anything is uploaded.
- **Allowed formats** (the `file_name` extension): `pdf`, `docx`, `epub`, `txt`, `md`, `markdown`, `html`, `htm`. Any other extension is a `400` that lists the allowed formats.
- **Size**: at most 5 MB (5242880 bytes) after decoding. A larger file is refused before anything is uploaded, with an error naming the limit. Upload larger files in the portal.
- Send the file's content, never a file path or a URL: there is no upload from a URL. To keep files in sync with a URL, use a dynamic folder.
- **Workspace storage**: all knowledge base files of a workspace, uploaded and synced, share one storage limit (250 MB unless raised for the workspace). An upload that would go past it is a `413` whose message gives the usage, and nothing is stored. Check `fertigai_knowledge_base_usage` before a large upload, and delete files to make room. A workspace already above the limit keeps its files; only growth is refused.
- Uploading into a dynamic folder is a `409`.
- When the new file lands inside a folder that a branch has attached, that branch picks up the new file.

```
fertigai_knowledge_base_files_create {
  "name": "Opening hours FAQ",
  "file_name": "opening-hours.md",
  "content_text": "# Opening hours\n\nWe are open Monday to Friday, 9:00 to 17:00.",
  "parent_id": "kbi_..."
}
```

## Rename, move, delete
- **Rename** (`fertigai_knowledge_base_items_rename { id, name }`) works on folders and files. A renamed file is indexed again (`index_status` goes back to `INDEXING`), and branches that use it pick up the change.
- **Move** (`fertigai_knowledge_base_items_move { id, parent_id? }`) puts the item into the folder `parent_id`, or at the root when `parent_id` is omitted. A folder cannot move into itself or one of its subfolders (`400`). Branches that used the item through its old folder, and branches that have its new folder attached, both pick up the change.
- **Inside a dynamic folder** every item is read-only: rename, move and delete are a `409`, and so is moving an item into a dynamic folder. The dynamic folder itself can be renamed and deleted, but it stays at the root: moving it under a folder is a `409` too.
- **Delete** (`fertigai_knowledge_base_items_delete { id }`) is **permanent** and cannot be undone. Deleting a folder deletes everything inside it. The stored files are removed, and the deleted items are detached from every branch and workflow node that had them attached; those branches continue without them. Deleting a dynamic folder also deletes its script, schedule and run history. The tool returns `{}`. Before deleting, check which branches use the item (`fertigai_agent_attachments_get`) and tell the user.

## Dynamic folders
A dynamic folder mirrors a file tree that a script returns, for documents whose source of truth lives elsewhere (a wiki, a docs site, an internal API). The script runs on create, on its schedule and on Run now, and each successful run makes the folder match the tree: new files are added, changed files replaced, and files missing from the tree deleted. People can't edit inside the folder. Agents attach a dynamic folder, or anything inside it, like any other item, and pick up synced changes without being re-attached.

Dynamic folders are enabled per workspace by your organization's managers. While they are off, `dynamic: true` on create answers `404: dynamic folders aren't enabled for this workspace.`, and the sync tools answer a 404 that reads the same as an unknown id's. Folders synced while it was on stay readable and attached, but stop syncing.

### Creating one
1. Write the script and dry-run it with `fertigai_knowledge_base_sync_test { script }` until `status` is `success` and `tree` is what you expect.
2. Create the folder: `fertigai_knowledge_base_folders_create { name, dynamic: true, script, schedule }` (without `dynamic: true`, `script` and `schedule` are ignored and you get a static folder), with no `parent_id` (dynamic folders are always at the root; a `parent_id` is a `422`). The first sync starts right away. If it fails, the folder exists, empty, with the error in `last_error`.
3. Follow the sync with `fertigai_knowledge_base_items_get { id }` (`last_status`, `last_run_at`) or `fertigai_knowledge_base_sync_runs { id }`.

The type is fixed at creation: a folder can't become dynamic, or stop being dynamic. To stop syncing, set the schedule to `manual`, or delete the folder.

### The script
An ES module (TypeScript accepted) exporting `run(ctx)` that returns the `{ status, data }` envelope every function type returns (see functions.md), with an HTTP-style `status` from 100 to 599.
- A 2xx `status` needs `data`: an object, the root of the tree (below).
- Any other `status` fails the run; a string `data` (cut to 1 KB) becomes the error.
- A throw, a timeout (30 s for the script), a bad tree shape or a limit breach fails the run too.
- **A failed run changes nothing**: the folder keeps its last synced content, and the schedule keeps running.

`ctx` holds `ctx.trigger` (`create`, `schedule`, `run_now` or `test`), the workspace, and the folder's id and name. The script has the bindings a general function has (`http`/`fetch`, `secrets.get`, `integrations.*`, connections; see scripting.md), but not `functions.invoke`, `functions.schedule`, `tasks.*`, mail or short links.

### The tree
Each key of `data` is a name; each value is one of:

| Value | Meaning |
|---|---|
| `"https://…"` | a file, downloaded without credentials |
| `{ "$url": "https://…", "$headers": { "<Header>": "<value>" } }` | a file downloaded with those headers. Header values may contain `{{secret:KEY}}`, which is replaced with the workspace secret `KEY` only for the download |
| `"data:<mime>;base64,…"` | a small generated file, inline (at most 4 MB per run in total) |
| any other object | a folder, whose keys follow the same rules |

```ts
export async function run(ctx) {
  const res = await fetch("https://wiki.example.com/api/pages", {
    headers: { Authorization: `Token ${await secrets.get("WIKI_TOKEN")}` },
  });
  if (!res.ok) return { status: res.status, data: `wiki answered ${res.status}` };
  const pages = (await res.json()).data;
  const files = {};
  for (const page of pages) {
    files[`${page.slug}.md`] = {
      $url: `https://wiki.example.com/api/pages/${page.id}/export/markdown`,
      $headers: { Authorization: "Token {{secret:WIKI_TOKEN}}" },
    };
  }
  return { status: 200, data: { Handbook: files, "faq.pdf": "https://cdn.example.com/faq.pdf" } };
}
```

Put credentials in `$headers` as `{{secret:KEY}}`, never in the URL or as the literal value: the reference keeps the token out of the tree, the run history and the test output. Only https URLs on the standard ports (443, 8443) are fetched, never private or internal addresses, with at most 3 redirects; a file with `$headers` follows redirects only to the same origin. A file takes at most 20 headers and 8 KB of header text, and `Host`, `Connection`, `TE`, `Transfer-Encoding`, `Content-Length`, `Content-Encoding`, `Upgrade` and any `Proxy-*` header are refused (that file is skipped with a warning). Keys starting with `$` other than `$url` and `$headers` are a shape error.

**Names**: `/`, `\`, control and invisible characters are removed, whitespace and dots are trimmed from the ends, `.` and `..` are rejected, and names are cut to 255 characters. An empty name is skipped. When two names in one folder are equal ignoring case, the first wins and the others are skipped with a warning. Folders nest at most 10 levels.

**Formats**: from the name's extension, else the download's `Content-Type` (inline `data:` files: the extension only). The upload formats are supported (`pdf`, `docx`, `epub`, `txt`, `md` or `markdown`, `html` or `htm`); anything else is skipped with a warning.

**Identity**: a file is identified by its path inside the folder. The same path keeps its `kbi_` id, its attachments and its index state; only a changed file is downloaded into place and indexed again. A rename at the source is a delete plus an add.

### Warnings
A file that can't be synced (unsupported format, too big, download failed or timed out, bad or duplicate name, unknown secret key, a redirect to another origin) is skipped with a warning. It keeps its previous version if it had one, or stays absent if it's new, and the run succeeds as `success_with_warnings`. Warnings never delete a file. Each run keeps up to 200 warnings, each a `path` and a `reason`.

### Mass-delete guard
In a folder holding 10 or more files, a **scheduled** run whose tree would remove every file, or more than half of them, fails with `error_code` `mass_delete_guard` and the error "would remove N of M files; apply with Run now", and changes nothing. This catches a source that suddenly returns an empty tree, such as after an expired token. `fertigai_knowledge_base_sync_run` hits the same guard unless you pass `confirm_mass_delete: true`. The flow:
1. `fertigai_knowledge_base_sync_test { script, item_id }` with the saved script (from `fertigai_knowledge_base_sync_get`): `guard.triggered` is `true`, and `diff.removed` lists what would go.
2. Show the user that list and ask them to confirm.
3. Only after they confirm: `fertigai_knowledge_base_sync_run { id, confirm_mass_delete: true }`.

The create run is never guarded, because the folder starts empty.

### Schedule
`schedule` is `{ kind, every_minutes?, expression?, timezone? }`:
- `{ "kind": "interval", "every_minutes": 60 }`: every N minutes, 15 to 10080 (7 days).
- `{ "kind": "cron", "expression": "0 6 * * *", "timezone": "Europe/Berlin" }`: a 5-field cron expression in an IANA timezone (default `Europe/Berlin`); one that fires more often than every 15 minutes is a `422`.
- `{ "kind": "manual" }`: only on create and Run now.

A sync that is due while the previous one still runs is skipped. Changing the schedule computes the next run from now; changing the script doesn't start a run. After 3 failed syncs in a row, the workspace's Integrations admins get one email, and no other until a sync succeeds.

### Test
`fertigai_knowledge_base_sync_test { script, item_id? }` runs the draft script and checks its tree, without downloading anything or changing the folder. It returns `status`, `message`, `logs`, `tree` (each `path`, "/"-joined from the cleaned names, and `type` `file` or `folder`), `diff` and `guard`:
- `diff` compares the tree with `item_id`'s current contents (without `item_id`, every file is `added`): `added`, `changed` (paths whose source URL changed), `removed`, the `unchanged` count, and `skipped` (`path`, `reason`). A file whose content changed at an unchanged URL shows as unchanged here; the real run finds it.
- `guard`: `would_remove`, `total`, and `triggered` when a scheduled run would refuse this diff.

`{{secret:KEY}}` references are checked to exist and never resolved. The script really runs, so its own HTTP calls happen. A test counts as a function run.

### Run now and the run history
`fertigai_knowledge_base_sync_run { id }` starts a sync with the saved script and returns at once with its `run_id` (`ksr_...`). It's a `409` while a sync of the folder is still running, and a `429` when rate limited or when the workspace already has 2 syncs running (call again after the seconds the error names). Every run (create, schedule, Run now, test) counts as a function run.

`fertigai_knowledge_base_sync_runs { id }` lists the runs of the last 30 days, newest first: `id` (`ksr_...`), `trigger` (`create`, `schedule` or `run_now`), `status` (`running`, `success`, `success_with_warnings` or `error`), `error_code` (a fixed code such as `mass_delete_guard`, `script`, `limit` or `timeout`) and `error`, `started_at`, `finished_at`, `counts` (`added`, `changed`, `removed`, `unchanged`, `skipped`) and `warnings`.

**Redaction**: URLs in the run history, warnings, errors and test output carry no query string or fragment, and every secret value the run read or put into a header shows as `[redacted]`. No tool returns a secret value.

### Limits
| Limit | Default |
|---|---|
| Dynamic folders per workspace | 10 (`422` past it) |
| Files per dynamic folder | 1,000 |
| Folders in one tree | 1,000 |
| The tree itself, without `data:` content | 2 MB |
| Stored bytes per dynamic folder | 100 MB |
| Stored bytes per workspace, all knowledge base files | 250 MB |
| One file | the upload limit (50 MB), 60 s to download |
| Inline `data:` content | 4 MB per run |
| Folder depth | 10 |
| Script | 30 s; the script and the downloads together 10 minutes |

A run over a limit fails and changes nothing. `fertigai_knowledge_base_usage` returns `used_bytes`, `limit_bytes`, `dynamic_folder_count`, `dynamic_folder_limit` and `dynamic_folder_limit_bytes` (per dynamic folder), whether or not dynamic folders are enabled.

## Attaching to a branch
There is no separate knowledge base attach tool. Attach an item (a folder or a file) with `fertigai_agent_branch_configure`, by putting its `kbi_...` id in the `attachments.knowledge_bases` section, at branch level or on a workflow node. That section replaces the whole knowledge base attachment state, so read the current attachments first with `fertigai_agent_attachments_get` and send them back with the new id added. The full shape and the read-modify-write loop are in `references/attachments.md`.

## Example: upload a document and attach it
1. Create a folder: `fertigai_knowledge_base_folders_create { "name": "Product docs" }` returns `{ "id": "kbi_A", ... }`.
2. Upload a PDF into it: `fertigai_knowledge_base_files_create { "name": "Price list", "file_name": "prices.pdf", "content_base64": "JVBERi0...", "parent_id": "kbi_A" }`.
3. Check the upload: `fertigai_knowledge_base_list { "parent_id": "kbi_A" }` shows the file with its `index_status`; on `FAILED`, `index_error_message` says why.
4. Read the branch's attachments: `fertigai_agent_attachments_get { "agent_id": "agt_...", "branch_id": "br_..." }`.
5. Add `"kbi_A"` to `knowledge_bases.branch`, keep everything else, and send the whole `attachments` object back with `fertigai_agent_branch_configure`.

## Common mistakes
- Expecting `fertigai_knowledge_base_list` without `parent_id` to return only the root: it returns every item at every level. Pass a folder's id to see one level.
- Sending both `content_text` and `content_base64`, or neither.
- Base64-encoding a text file into `content_text`, or sending a binary file as `content_text`: text goes in `content_text` as is, binary files go in `content_base64`.
- A `file_name` without one of the allowed extensions, or relying on `content_type` to set the format.
- Uploading a file over 5 MB over MCP: use the portal.
- Deleting a folder that branches still rely on: the delete is permanent and detaches every item inside it from every branch.
- Uploading, renaming, moving or deleting inside a dynamic folder: its contents are read-only (`409`). Change the script instead.
- Putting a token in a dynamic folder's tree, URL or script output: use `{{secret:KEY}}` in `$headers`.
- Passing `confirm_mass_delete: true` without showing the user the test diff first.
- Retrying an upload that got a `413`: the workspace storage is full; delete files or ask for a higher limit.
- Attaching with a partial `attachments` object: it replaces the whole state and can detach every function. Read first, then send everything back.
