---
name: data-designer
description: Work with an existing Avo tracking plan through the Avo MCP. Use to explore and search events, properties, and metrics; look items up by exact name or id; list items by structural filters; review and prioritize branches; design tracking for a new feature or PRD against the existing plan; make small branch edits (rename, allowed values, attach properties); implement a branch's changes in source code; and combine Avo with a data MCP (Amplitude, Mixpanel, PostHog, BigQuery, Snowflake, Databricks, Redshift) to diagnose tracking gaps. Triggers on "what events do we have for", "how is X tracked", "add tracking for", "design tracking for", "review the X branch", "what's on branch X", "implement the X branch for [source]", "look up [event/property/metric]", and analysis prompts like "where are users dropping off" or "how is [funnel] performing". If the workspace is empty or brand-new, use the data-designer-new-plan skill instead.
---

# Avo MCP

This skill teaches the agent how to use the Avo MCP server to read and write a customer's *existing* tracking plan. It is the playbook for exploring, searching, designing-against, reviewing, and implementing a plan that already has a meaningful taxonomy, plus the policies and gotchas that keep agents from breaking main.

If the workspace is empty or brand-new and the team is deciding what to track from scratch, use the **data-designer-new-plan** skill instead. Quick empty check: run `search` with `itemType: "event"` and no `query`; very few results means greenfield — switch to that skill.

The Avo MCP server runs at `https://mcp.avo.app/mcp` and exposes these tools:

Read tools: `list_workspaces`, `describe_tool`, `search`, `get`, `list_branches`, `give_feedback`.

`describe_tool` tells you what a call accepts. The tool definitions sent on connect are deliberately short, so call `describe_tool()` for an overview of every tool and `describe_tool(tool:"save_items", type:"<type>", op:"<op>")` for the exact fields of an item type before your first write of that type in a session. Unknown values return an error listing the valid ones.

`get` looks up a single item by id or exact name. It supports `type` values `event`, `property`, `metric`, `category`, `property_bundle`, `source`, `destination`, `group_type`, `event_variant` (by the base event's id plus `variantId`; never by name), `journey` (by id), `workspace_config` (no id), and `branch` (`branchId` or `branchName`, plus `include`: `overview`, `all_changes`, `event_changes`, `property_changes`, `implementation_guide`, `code_snippets`). Item types are snake_case; the camelCase spellings (`propertyBundle`, `groupType`, `eventVariant`, `workspaceConfig`) still work but are deprecated. Use `type: "workspace_config"` to retrieve the workspace's tracking plan audit rules — i.e. the workspace-wide event naming, property naming, casing, and validation rules — before proposing any new events or properties.

Write tools (require the `write` scope): `workflow` (actions `create_branch`, `update_branch_description`, `pull_main`, `set_source_language`, `import`) and `save_items`.

Every `save_items` item has the shape `{op, type, id?, name?, tempId?, fields?}`: `op` is `create` (default), `update`, `archive`, or `unarchive`; `type` is one of `event`, `property`, `event_variant`, `property_bundle`, `metric`, `category`, `source`, `destination`, `group_type`; `id` is the identity id on update/archive/unarchive (`event_variant` passes `baseEventId` + `variantId` inside `fields`); `name` is required on every create; `tempId` is create-only and referenced as `"$tmp:<tempId>"`; `fields` holds the type-specific fields exactly as `describe_tool` lists them. Scalar edits (renames, description, type) go in `fields.set`; collection changes (`addProperties`, `addAllowedValues`, `addCategories`, …) stay at the top level of `fields`. `description` is create-only (on update use `set.description`). Unknown keys are rejected with an error that repeats the fields the type accepts.

```json
{
  "branchId": "<branch>",
  "items": [
    { "op": "create", "type": "property", "tempId": "checkout_method", "name": "Checkout Method",
      "fields": { "description": "How the user paid.", "propertyType": "string", "sendAs": "event", "addAllowedValues": ["Card", "Apple Pay"] } },
    { "op": "create", "type": "event", "name": "Checkout Completed",
      "fields": { "description": "Sent when a user successfully pays and their order is placed.", "properties": ["$tmp:checkout_method"], "sources": ["<sourceId>"] } },
    { "op": "update", "type": "property", "id": "<propertyId>", "fields": { "set": { "name": "Email" } } }
  ]
}
```

The MCP never merges. Merging a branch to main always remains a human step in the Avo web app.

---

## Flow 1: Start session (bootstrap)

Runs once per session, on the first prompt of any kind. Required before any other workspace-scoped tool.

Trigger: any prompt.

Steps:

1. Call `list_workspaces`.
2. If the user named a workspace (by name or id) in their prompt: set that as the active workspace, respond "Workspace set to [Workspace Name]", and continue answering the original question.
3. Else if the user has access to exactly one workspace: set it active silently and continue.
4. Else: return a numbered list of workspaces the user has access to and ask which one they would like to use. Wait for the user to select, then set it active and continue.

Hold the active `workspaceId` in conversation state for the rest of the session. Every workspace-scoped tool needs it.

---

## Flow 2: Explore the tracking plan

Open-ended discovery by meaning.

Trigger prompts:
- "What events do we have for signup?"
- "How do we track a successful checkout?"
- "Is there anything that captures onboarding completion?"

Steps:

If Smart Search is enabled in the workspace:

1. `search` with `query` set to the user's phrasing (semantic mode). Default `itemType` is `event`; widen to other types when the user's phrasing implies it.
2. When the user's phrasing also constrains structurally (e.g. "events on the iOS source", "metrics in category Y", "events with the `product_id` property"), combine the semantic `query` with filter fields (`sources`, `categories`, `properties`, etc.) on the same `search` call to narrow the result set before paging through hits.
3. `get` on each promising hit by id.
4. Report back with the real names returned by `get`, not the semantic paraphrase. Ask if that answered the user's question.

If Smart Search is not enabled:

Return: "You don't have Smart Search enabled in your workspace, so I can only search by exact item names or IDs."
- If the user is a workspace admin: include a short guide on how to turn Smart Search on.
- If the user is not an admin: recommend they ask a workspace admin to enable it.

---

## Flow 3: Find by exact name or ID

Targeted lookup of one item.

Trigger prompts:
- "How is the Signup Completed event defined?"
- "What does the `product_id` property look like?"
- User pastes a name or id.

Steps:

1. `get` with the exact name or id.
2. If `get` finds a match: return the spec of the item in a format that answers the user's question. Ask if that answered their question.
3. If the user pasted multiple names or ids at once: prefer a single filter-mode `search` call (e.g. `itemType: "event", eventNames: ["A", "B", "C"]`) over calling `get` once per name. One call returns the whole set and respects `maxResults` / pagination.
4. If `get` does not find a match:
   - If Smart Search is on: `search` as a fallback (the miss is likely a slight mismatch).
     - If `search` returns at least one hit: `get` on the top hit's id, then return the spec.
     - If `search` returns no hits: tell the user no close match was found, and ask for an exact name/id or a more specific phrasing.
   - If Smart Search is off: tell the user the exact name or id wasn't found, and explain Smart Search would enable fuzzy fallback.

---

## Flow 4: Get a filtered list of items

Structured listing across the plan. Uses `search` in filter mode (no `query`, structural filters instead).

Trigger prompts and how each maps to filter fields:

- "What events is the `product_id` property on?" → `itemType: "event"`, `properties: ["product_id"]`
- "Which events have the `signup` category?" → `itemType: "event"`, `categories: ["signup"]`
- "Which events are name-mapped to `page_view`?" → `itemType: "event"`, `nameMapping: { kind: "matchesAny", names: ["page_view"] }`
- "Which properties are on the `Account Created` event?" → `itemType: "property"`, `eventNames: ["Account Created"]`
- "Which events are tracked from the iOS source?" → `itemType: "event"`, `sources: ["iOS"]`
- "Which events have variants?" → `itemType: "event"`, `includeVariants: true`

Steps:

1. Pick `itemType` from the user's phrasing: `event` (default), `property`, `metric`, `event_variant`, `category`, `property_bundle`, or — to enumerate workspace metadata — `source`, `destination`, `group_type`. Those three return the whole list in one response. For journeys, use Flow 5: journey listings are paged differently.
2. Translate the phrasing into one or more filter fields: `tags`, `categories`, `sources`, `eventNames`, `variantNames`, `properties`, `nameMapping`. Multiple values in one array are OR'd. Multiple keys are AND'd.
3. Call `search` with those filters and no `query` field. This is filter listing mode (cap 500, default 10). Set `includeVariants: true` when the user asks for events with their variants.
4. Return: a one-line summary of what was filtered for ("Events with the `product_id` property"), then the list of results.
5. If the result set hits `maxResults` and there is a `nextPageToken`, offer to paginate. When you do, repeat every original parameter (`workspaceId`, `itemType`, filters, branch, `maxResults`) plus `pageToken` — the token alone is not enough, and omitting `workspaceId` can resolve the next page against a different workspace.

Notes:

- For metrics, `categories` and `sources` filters do not apply. Use `tags` or direct item-name lookup instead.
- `nameMapping` is a tagged object discriminated by `kind`, not a magic-string sentinel:
  - `kind: "any"` — items that have at least one name mapping (regardless of mapped value).
  - `kind: "matchesAny"` — items whose mapped name is in the `names` array (`names` is OR'd within the list). With `includeNoMapping: true`, items with no mapping rule also pass.
  - Omitting the `nameMapping` field entirely means "no filter on mapping" — different from `kind: "any"`.

---

## Flow 5: Review a journey

Look up how a journey is defined. Journeys are read-only in the Avo MCP: they can be listed and fetched, not written.

Trigger prompts:
- "How is the signup flow defined?"
- "What's the checkout journey?"
- "Show me the onboarding journey"

Steps:

1. `search` with `itemType: "journey"` and **no `query`**: journeys can only be listed, never searched by meaning, and the server also rejects content filters such as `tags` for them. Pass `branch` to list a branch's journeys (default is main); it takes the branch id, so resolve a branch name with `list_branches` first. Listings return 25 per page by default; pass `maxResults: 100` to need fewer pages. Follow `nextPageToken`, repeating every original parameter, through the final page, and collect every journey with the requested name. Journey names can repeat or be blank: if more than one journey matches, or the match has no name, show the candidates with their ids, screen counts and descriptions, and ask the user which one before calling `get`.
2. `get` with `type: "journey"`, the journey's `id`, and the same branch as `branchId` when step 1 used `branch` (omit it only for main). Without it, `get` reads main, so a journey that only exists on the branch isn't found and one edited on the branch comes back as main's version.
3. Present the journey with its steps and the events and properties it references. If no journey matches, fall back to matching metrics (`itemType: "metric"`), which often capture the same intent, and say so.
4. If the user wants to change the journey, tell them journeys are edited in the Avo web app; the MCP can only change the underlying events and properties on a branch.

---

## Design intake gate (any request to create or design tracking)

A customer will rarely hand you a clean brief. Expect "create events for onboarding" or "add tracking for checkout" — and convert it, on your own initiative, into the full workflow below *before* you propose or create a single item. A short prompt is not permission to skip any of this.

1. **Bootstrap** the workspace (Flow 1).
2. **Read the rules** — `get { type: "workspace_config" }` — and state the casing, structure, and tense (and word choice, e.g. past tense, "clicked" vs "pressed") you will follow. Fall back to Avo's default only if none are configured, and say so.
3. **Recon with both lenses** — a semantic `search` (by meaning) **and** a structural filter `search` (by `categories` / `sources` / `properties`) — for items that already exist, and reuse them. The two lenses catch different things; running only one misses reusable items.
4. **Anchor a purpose** — if the prompt names no goal, ask (or state the assumption for) which metric or funnel the events serve. Design to the question the data must answer, not to the feature.
5. **Deliver** events (each in a category) **plus at least one metric you propose** (e.g. a conversion or drop-off funnel metric), tied to that purpose, in the workspace convention.

This skill covers the **existing-plan** case — follow **Flow 7** below; its steps elaborate each point. If recon shows the workspace is empty or near-empty, switch to the **data-designer-new-plan** skill (Flow 6, Kick off a new taxonomy).

---

## Flow 7: Design data for a product update

The big write flow. Takes a product requirement file or designs and produces a tracking plan branch. Use when the workspace already has a meaningful taxonomy and the user is adding to it; if the workspace is empty, use the **data-designer-new-plan** skill instead.

Trigger prompts:
- "Design tracking for this product requirement file"
- "Add tracking for the new onboarding flow"
- "Set up analytics for [feature]"
- "Improve our existing tracking for [area]"

Steps:

1. Analyze the context. If it includes designs (e.g. Figma frames), use them; otherwise rely on the text.
2. Check that the product update has clear problems, goals, and target metrics. If any of these are vague or missing, pause and ask the user:
   - "What problems is the team trying to solve with this product update?"
   - "What metrics are you hoping to move?"
   
   Good tracking design starts from the question the data needs to answer, so wait for the answer when the user is there to give it. When they aren't, or the spec answers it, state the purpose you are designing for and go on.
3. **Recon with both lenses.** Run a semantic `search` (by meaning, e.g. `query: "onboarding"`) **and** a structural filter `search` (by `categories` / `sources` / `properties`, no `query`) to see which events and properties already exist — the two lenses surface different items. `get` the promising hits. Reuse what exists rather than creating a duplicate, because two items with one meaning split analysis. Run recon even when the prompt is one line.
4. Read the workspace's tracking plan audit rules by calling `get` with `type: "workspace_config"` (which returns event naming, property naming, casing, and validation rules) to determine what naming convention to use for any new items you propose.
   
   When proposing new items, always look at what already exists in this workspace's tracking plan and match the patterns you find there. Specifically:
   - **For events.** Look at existing event names, especially in the same category or area. Match their structure (object-action vs action-object), casing, tense, and word choice. If the user is adding a step to an existing funnel, follow the start/step/complete pattern already in use.
   - **For properties on a specific event.** First look at the other properties already on that event. Match their casing, prefix style (e.g. `Product Name` / `Product ID` / `Product Category`), and how they describe state.
   - **For properties in general.** Also look at how the same kind of value is named elsewhere in the plan. If counts elsewhere use `X Count`, do not introduce `Number of X` on a new event.
   - **When multiple patterns exist.** Propose the most common one as the default and show the alternatives so the user can choose. Do not pick silently.
   
   Follow the rules in "Tracking design principles" below. See `examples/seed-taxonomy-reference.json` for naming, category, and funnel patterns to draw from when nothing comparable exists in the plan yet.
5. **Design review.** Before you show the proposal, run the two lists from "Tracking design principles" and show them with it:
   - **Item lifecycle**: each item the feature touches, and whether it can be created, changed, archived or deleted, restored, or reused, checked in the product.
   - **Control list**: every control and entry point on the screens in scope, with the event and value it will send. Split any value sent from two controls; add or explicitly leave out any control with no event.
   Then check each event against "Pick the simplest shape" and "Context describes the thing acted on".
   Last pass, one new event at a time (the same six steps a team skill made by tracking-plan-patterns uses; with both skills, run it once):
   1. **Nearest existing event.** Write down the existing event closest to it: the same item, or the same kind of action on another item. Use its verb, shape and property pattern (ids, before and after, what-changed property), or give the reason in one line.
   2. **Word check.** If the description says what one of the plan's action words means ("gone for good", "a flow began", "goes out to a person"), the name uses that word. A button label is not a reason for a new verb.
   3. **Field, flow or item.** A field of an existing item is a new value on that item's update event. A flow is a start and finish pair. A new item gets its own lifecycle events. When two fit, copy the nearest existing event.
   4. **Two rows, one event.** Control list rows that send the same event with the same values get a value that tells them apart, or a reason nobody needs to.
   5. **Rules not followed.** Every plan or team rule the design does not follow is listed with its reason at the top of the open questions. The proposal shows the version that follows the rule and offers the other as an option.
   6. **Item ids.** Every new event, and every reused event sent for a new moment, that is about a stored item sends that item's id, and its parent's id when the item lives inside another one. This includes events about time spent on an item (a session, a timer, a playback) and events where the item is only the context. If the nearest existing event leaves the id off, say so in one line instead of copying the gap.
6. Return: a plan of what to reuse and what to create, every new event in a category, and **at least one metric you propose** (e.g. a conversion or drop-off funnel metric) tied to the problem the user named — propose the metric, don't just ask which one matters. Anchor every event back to the question it answers. Ask the user one of three things:
   - a) Do they have questions about decisions made?
   - b) Do they want to change something?
   - c) Should we proceed to create a branch?

Branch on the user's response:

- a) **Have questions** → return the reasoning behind the decisions made, then re-ask.
- b) **Want to change something** → take the change, update the plan, and re-ask.
- c) **Proceed to create a branch:**
   1. `workflow` with `action: create_branch` → returns `branchId`.
   2. `describe_tool(tool:"save_items", type:"<type>", op:"create")` for each type you are about to write, then `save_items` (batch, max 50 items) with the planned events, properties, and variants as `{op, type, name, tempId?, fields}` items. Use `tempId` for forward references inside the batch.
   3. Return: a summary of what was done with a link to the branch. Recommend reviewing changes. Ask if they want to update the branch to "ready for review" and add reviewers.
   4. The user reviews in the Avo app and manually changes branch status and adds reviewers.

---

## Flow 8: Update a branch (small edits)

Sub-flow for non-breaking updates: filling in allowed values, adding categories, adding stakeholders, renaming, retyping, attaching properties to events.

Trigger prompts:
- "Create the missing allowed values for the screens I created"
- "Add categories and stakeholders for all the new items"
- "Rename `user_email` to `email`"

Steps:

1. If a branch is already in conversational context: use it.
2. If no branch is in context: ask the user whether to create a new branch or use an existing one.
   - If create: `workflow` with `action: create_branch` → returns `branchId`.
   - If use existing: `list_branches` or confirm the branch by name, then take that `branchId`.
3. `get` to resolve each target by name → `eventId` / `propertyId`. Never invent ids.
4. `save_items` with `op: "update"`, the item's `id`, and only the fields that change inside `fields` (renames in `fields.set.name`; allowed values in `fields.addAllowedValues`; categories in `fields.addCategories`). Call `describe_tool(tool:"save_items", type:"<type>", op:"update")` first if you have not written that type yet this session.

Context: this is the "non-editors making non-breaking changes" entry point, and it works equally well for editors making small fixes.

---

## Flow 9: Prioritize branches

Help the user pick which branch to tackle next.

Trigger prompts:
- "What branches am I assigned to review?"
- "What's on my plate in Avo?"

Steps:

1. `list_branches` filtered by status `ready for review` and reviewer set to the current user.
2. `get` with `type: "branch"`, `branchId`, and `include: ["overview"]` to read status and reviewers for each.
3. Return: the list of "ready for review" branches assigned to the user, ordered from oldest to newest by `creationDate` (the MCP does not expose a per-reviewer assignment timestamp; `creationDate` is the deterministic proxy for "has been waiting longest"). Ask which one they want to review.

---

## Flow 10: Review a branch

Walk through what's changing on a specific branch.

Trigger prompts:
- "Help me review the branch checkout-updates"
- "What's on branch X?"

Steps:

1. `list_branches` to resolve the branch name to a `branchId`.
2. `get` with `type: "branch"`, `branchId`, and `include: ["implementation_guide"]` (or `["all_changes"]`) for the structured diff.
3. Return the structured diff. Ask if the user wants to see code snippets for any specific source (which is the entry point into Flow 11, Implement a branch).

Note: if the branch touches a journey, the structured diff covers the underlying event and property changes.

---

## Flow 11: Implement a branch

Hand off branch changes into source code, then close the loop.

Trigger prompts:
- "Implement the update-signup-flow branch for iOS"
- "Get me the code changes for branch X on web"

Steps:

1. `list_branches` to confirm the `branchId`.
2. `search` with `itemType: "source"` and no `query` to resolve `sourceId` — returns the workspace's sources as a markdown table; pick the matching `id` from the table.
3. If the user specified a source in their prompt: skip to step 5.
4. If no source was specified: return the list of sources and ask which source(s) they want the diff for. Wait for the user to specify.
5. `get` with `type: "branch"`, `branchId`, `include: ["code_snippets"]`, and `sourceId` for the requested source. One source at a time; this call is expensive.
6. Agent implements the branch changes locally and commits them. Before calling it done, build a **test table** from the design's control list: one row per control or backend action, with the expected event and key property values. Test each row in the running app with the source's debugger (or the Avo Inspector stream), and check backend events in the server log. One user action should send exactly one event; record pass or fail per row and fix what fails. **Do not push automatically.** Summarize what was committed (files touched, commit message) and ask the user to confirm before running `git push`. If the user prefers a patch-only path (no commit, no push), offer to leave the changes uncommitted in the working tree instead.
7. On user confirmation: push to git, with the test table in the pull request. Peer review happens in the customer's git workflow.
8. Once the git branch is merged: ask the user if they want to merge the Avo branch (only when all branches are fully implemented), or ask whether to push the source changes into a different branch to merge. Provide the link to the diff view of the branch.
9. The user clicks the link and merges from the Avo app.

Sub-prompt: "Are there branches I can merge now?" → return the list of branches that are ready to be merged and would otherwise leave git out of sync. Ask if the user wants to merge them.

---

## Flow 12: Analyze data (cross-MCP)

Multi-MCP rocket flow combining Avo with the user's data tool: any MCP that can query their actual event or warehouse data (Amplitude, Mixpanel, PostHog, BigQuery, Snowflake, Databricks, Redshift, and so on).

Trigger prompts:
- "Where are people dropping off in the signup funnel on mobile?"
- "How is the checkout funnel performing this week?"
- "Why are completion rates dropping for signup?"

Steps:

1. Use the Avo MCP to check whether the relevant funnel, event, or property is defined in Avo (Flow 2 or Flow 4 depending on phrasing).
2. Check whether a data MCP is connected (any MCP that can query the user's actual data: product analytics like Amplitude, Mixpanel, PostHog, or a warehouse like BigQuery, Snowflake, Databricks, Redshift).
3. **If a data MCP is connected:** use it to query the data behind the question.
4. **If no data MCP is connected:** ask the user what tool they use to query their event or warehouse data, and suggest they connect the corresponding MCP. Pause the flow there.
5. If the data returns gaps or anomalies that look like a tracking-plan issue: report what's missing. Example: "One of the signup events is missing the `Platform` property."
6. Suggest drafting an Avo branch to fix the gap. Example: "Add the `Platform` property to the [event]."
7. Wait for the user to approve the plan.
8. On approval: drop into Flow 7 at the "proceed to create a branch" step.

Keep phrasing tool-agnostic. Refer to "the connected data MCP" in user-facing messages, not a specific vendor, so the same flow works regardless of stack.

---

## Tool selection cheatsheet

When the user describes by **meaning** (a fuzzy concept, a feature, a goal): use `search` in semantic mode with `query`. This is Flow 2.

When the user names an **exact item** or pastes an id: use `get`. This is Flow 3.

When the user names a **structural relationship** ("events with property X", "metrics in category Y", "items mapped to Z"): use `search` in filter mode with no `query`. This is Flow 4.

When the user asks about a **branch by name**: use `list_branches` to resolve, then `get` with `type: "branch"` — `include: ["overview"]` for status and reviewers, `include: ["implementation_guide"]` for the diff.

Prefer `include: ["implementation_guide"]` over `include: ["code_snippets"]` for review intent. Snippets are expensive and rarely what review-mode users want.

Default branch for `get` is `main`. When inspecting items on a non-main branch, pass the branch explicitly.

When the user (or a flow) needs the workspace's **audit rules** (naming convention, casing, validation rules) — for example before proposing new events or properties in Flow 6 or Flow 7 — use `get` with `type: "workspace_config"`. This is the canonical way to retrieve them; there is no separate audit-rules tool.

---

## Writing to a branch

Writes always happen on a branch. Never on main. The MCP never merges; merge stays in the Avo web app.

The first write tool call in a session triggers a scope escalation browser prompt (read → write). Warn the user once that they will see a re-auth prompt, then proceed.

Before the first `save_items` write of a type in a session, call `describe_tool(tool:"save_items", type:"<type>", op:"<op>")` and put the type-specific fields inside the item's `fields` object (see the item shape above). A validation error repeats the fields the type accepts — read it and retry rather than guessing.

Use `tempId` to cross-reference newly-created items inside a single `save_items` batch. A new property gets `tempId: "prop_new_1"`; a new event references it in its `fields.properties` list as `"$tmp:prop_new_1"`. `tempId` only works within one batch (max 50 items); across batches, use the real id returned from the previous call.

Batch writes: one `save_items` call with twenty items rather than twenty calls.

`op: update` on a property modifies it everywhere it is used, not just on one event. If the user means "change this on one event only", they likely want an event-scoped override, not a property edit. Confirm before running destructive-sounding changes.

After any write, always link the user to the branch in the Avo web app and remind them that merge is a human step.

---

## Tracking design principles

Reference for Flow 7 (Design data for a product update). Use these as the design rules when proposing new events and properties to a user.

### Match existing patterns first

Before applying any abstract convention, look at what already exists in the plan. A workspace with a year of tracking has a real working convention encoded in its current names, and proposals that diverge from it create exactly the duplicates and inconsistencies the plan is supposed to prevent.

**For events.** Look at existing event names, especially in the same category or product area. Match their structure (object-action vs action-object), casing, tense, and word choice. If the user is adding a step to an existing funnel, follow the start/step/complete pattern already in use rather than inventing a parallel pattern.

**For properties on a specific event.** First look at the other properties already on that event. Match their casing, prefix style, and how they describe state. If existing properties on the event are `Product Name`, `Product ID`, `Product Category`, a new property should be `Product Color`, not `productColour` or `Color`.

**For properties in general.** Also look at how the same kind of value is named elsewhere in the plan. If counts elsewhere use `X Count`, do not introduce `Number of X` on a new event. If state snapshots elsewhere use the `Current X` prefix, follow that.

**When multiple patterns exist.** Propose the most common one as the default and surface the alternatives so the user can choose. Do not pick silently. Example: "I see both `Product ID` and `Product Id` used in the plan. `Product ID` appears on six events and `Product Id` on one; I'll go with `Product ID` unless you'd rather standardize the other way."

**Fall back to the abstract convention only when nothing comparable exists yet.** This is the case in Flow 6 (kick off a new taxonomy) or when entering a category that has no neighbors in the plan.

### Naming convention

Three dimensions matter, in this order:

1. **Structure.** Avo's recommended default is **object-action** (`Signup Completed`, `Cart Updated`, `Message Sent`). Action-object is also valid but less common in modern plans.
2. **Casing.** Avo's recommended default is **Title Case**. Other valid options: `snake_case`, `camelCase`, `PascalCase`, `lower case`, `kebab-case`. Pick one and stick to it. Some downstream destinations require specific casing, so check first.
3. **Tense.** Avo's recommended default is **past tense** (`Signup Completed`, not `Signup Complete`).

A naming convention may also include a set of allowed words. For example: "always use `game`, never `match`". When proposing names, prefer words the user has already used and flag synonyms for confirmation rather than silently substituting.

### Event design

**Use a start-milestone-complete pattern for any funnel**, because it makes drop-off visible without extra work. The seed taxonomy uses this pattern for Signup, Purchase, Subscription Upgrade, Subscription Downgrade, and Onboarding. Example: `Purchase Started`, `Purchase Step Completed`, `Purchase Completed`.

**Track actions, not UI elements.** `Signup Completed` is the action. `Complete Signup Button Clicked` is the UI. Names tied to UI elements rot the moment the button copy or layout changes. If button context matters, capture it as a property on the action event (`Button Copy`, `Button Location`). For interaction events, where the values do name controls, see "Granularity: one value per control".

**Push back when the user proposes an anti-pattern name.** Do not silently accept a name you would not propose yourself. When the user offers a vague or UI-coupled name like `Button Clicked`, `Event Happened`, `User Action`, or `Page Loaded`, say what is missing (which button, which action's outcome, on which surface) and propose a clearer alternative that follows the workspace's audit rules (retrieved via `get` with `type: "workspace_config"`). If the user insists, capture their reasoning in the event description so the choice survives the conversation.

**Build deep events, not many shallow ones.** A deep event has many properties that describe variations of the same user action; a shallow event would split each of those variations into its own thin event. The alternative (`Profile Picture Updated`, `User Name Updated`, `Birth Date Updated` as separate shallow events) fragments analysis and inflates the plan. Prefer one deep `Profile Configured` event with a `Profile Configuration Action` (Add / Update / Remove) and a `Profile Configured Item` (which field) — see `examples/seed-taxonomy-reference.json` for the worked example.

**An action with several outcomes is still one event — put the outcome in a property.** When a single user action can resolve more than one way — a payment that succeeds, is declined, needs extra verification, or is still processing; a setup step the user completes or skips — that is one event with an outcome property, not one event per outcome. Model `Payment Attempted` with a `Payment Outcome` of `Succeeded` / `Declined` / `Requires Authentication` / `Processing`, not separate `Payment Succeeded` and `Payment Failed` events. Splitting by outcome fragments the funnel and throws away the denominator: with one event you can ask "what share of payment attempts were declined?"; with two you've lost the attempt count, and every new outcome forces a new event. Same for a skippable step — model a `Step Outcome` (`Completed` / `Skipped`), not a separate skip event.

**Track only what matters.** Pre-release purpose meetings should produce a small set of events tied to the metrics the team committed to. Resist the urge to instrument everything. More events means more cost, more privacy surface, and more noise.

**Front-load events at the start and end of every important funnel.** The drop-off between the door and the conversion is where the insight lives. Always create both endpoints first, then fill in the milestones that matter.

### Item lifecycle and verbs

Before naming anything, list every item the feature touches (the main object and each part of it that a user can change on its own) and what can happen to it. Check each answer in the product or the code; do not guess.

| Question | Why it matters |
|---|---|
| Can it be created, changed, and taken away? | Each of these is a moment someone will ask about. A missing one is the most common gap. |
| When it is taken away, does it go to an archive, can it be restored, or is it gone? | Decides the verb: `Archived` (it has an archive and can come back), `Deleted` (it is gone), `Removed` (taken off another item that still exists, like a property removed from an event). |
| Does it live in one place, or can it be reused across items? | A reusable item has its own lifecycle; a part that lives in one place may be a configure action on its parent. |

Then match the plan's own verbs: look at how comparable items are named (`X Created`, `X Updated`, `X Archived`, `X Deleted`) and use the same words with the same meaning. If the workspace naming rules (`workspace_config`) are missing a word the plan already uses, say so and let the user add it, rather than picking a less accurate word to pass the audit.

**A part with its own lifecycle gets its own events.** When a part of an item can be created, changed and deleted on its own, and someone will ask how often that happens, give it its own `Created` / `Updated` / `Deleted` events (with an update action property), following the closest existing pattern in the plan. Folding it into the parent's configure event as one "Update X" action loses which part changed and where. This does not contradict "Build deep events": a field of one item (a profile's name or birth date) is still a configure action on that item; a part that has its own id, can exist many times on its parent, and is added and deleted on its own (a rule on a pipeline step, a node in a journey) is an item.

### Pick the simplest shape

When a new need comes up, try these in order and stop at the first that works:

1. **A value** on a property the event already has. If the property applies to every case, give the cases where it does not apply an explicit value (`No tabs`, `None`) instead of leaving it out.
2. **A variant** of the existing event, when a set of properties only makes sense in one case.
3. **A property that is sometimes sent.** Avoid it: analysts cannot tell "not sent" from "forgot to send".
4. **A new event**, only when none of the above carries the meaning.

Also check whether an existing property already answers the question (a screen name, a location, a tab) before adding one.

**Reuse interaction events across features.** If part of a new screen works like a screen that already has its own event (a setup screen with copy and download buttons, a search box, a share dialog), send that existing event with the new item as context. Do not copy its values onto the new screen's interaction event.

**Track each piece of state in one place.** If the drawer-open event carries the tab, switching tabs sends that event again with the new tab; do not also add tab values to an interaction event.

### Granularity: one value per control

Event names describe the action, not the widget (see "Track actions, not UI elements"). The values inside an interaction or location property are different: they should tell apart every control the user sees as different.

- **One value per distinct control.** If two different buttons or entry points send the same value, split it (`Open events picker` and `Open properties picker`, not `Open picker`; `Zoom In` and `Zoom Out`, not `Zoom`). Two ways to do the same thing (a Close link and the Esc key) can share a value.
- **Keep "where" apart from "what".** What the user did goes in one property (an interaction type); where they started it goes in another (a location). Do not mix them in one list of values.
- **Run a control list.** Before proposing, list every control and entry point on the screens in scope, from the designs, screenshots or code, with the event and value each one will send. Any value sent from two controls is either split or justified in its description. Any control with no event is either added or explicitly left out.
- **Check what reads it downstream.** For each reused event, new value and new event, look up the workspace's destinations, name mappings and gateway transformations (and any GTM, Segment or ad platform setup the user shares) that match it. List what must be added or changed by name, and what happens downstream if nothing changes. A change upstream (a new value, a property newly sent, a new source) can also change what an existing transformation, filter or function does with data that already flows: check each one that reads it. Platform names (GA4 `purchase`, Meta `Purchase`) keep the platform's spelling. Check every new property against the workspace's PII flags and each destination's allow list: personal data never reaches a destination that does not allow it.

### Sources and gateways

An event that is right in the plan can still be flagged once it ships if its sources don't match how its traffic arrives. Before a new event, or a new source on an event, is done:

- **Copy the sources of the closest sibling event**, not just the source the code sends from. If siblings sit on extra sources (often legacy ones), add those too or ask why they are there.
- **Follow each source to its destinations, then to the gateways that read them.** For each source the event is on, list its destinations. For each destination, find any gateway that reads its traffic (`get` with `type: "gateway"` and read its inputs and outputs, or ask which tool the gateway sits on, such as Segment). Confirm the gateway has an input for that source and that the event is routed to it from that source: the event's sources list shows "Segment (gateway ...)" next to the source. Then `search` with checkpoint kind `gatewayInput` to see what the plan expects at that input. If the source has no input on the gateway, say so in the design: add the input and route the source's events. Don't leave it for Inspector to report as "Event unexpected on source".
- **Check the neighbours.** If no other event from that source goes through the gateway, the gap is the whole source, not just the new event, and the design says so.
- **Say when a gateway can't tell two sources apart** (for example two web sources sharing one Segment source), and pick in the design: add the event to both sources, or fix the gateway input. Don't leave it for Inspector to find.
- **Merge the Avo branch before or with the code.** Code that ships first is flagged "Property unexpected on event" until the plan is merged.
- **Expect a short tail after a property becomes required.** Users on old builds send "Required property sometimes missing" for about a day. Treat it as a bug only if it keeps coming from the new version.

### Keep the review out of the descriptions

The lifecycle list, the control list and any notes about the code are working material for the review. They are not descriptions. Names and descriptions still follow "Write for the data consumer, not the implementation": no mention of the backend, the API, retries, timeouts, units the code uses, or which system sends the event (that belongs in the event's sources). Translate status words from the spec into what the user experienced; do not upper-case or title-case them.

### Context describes the thing acted on

Properties that say which item an event is about (an id, a name, a type) describe the thing the user acted on, not the screen or tab around it. If a user edits a card for one sub-item on a page about its parent, send the sub-item. Only actions on the whole page (a page-wide search or filter) send the page's item.

### Property design

**Be explicit about what the property describes.** Do not name properties `Product` or `ID`; use `Product Name`, `Product ID`, `Product Category`, `Product Type`, `Product Price`, `Product SKU`. The seed taxonomy follows this pattern strictly.

**Pick a count format and reuse it.** Examples: `Product List Item Count`, `Current Product List Filter Count`. Or `Number of Passengers`. Or `Num Passengers`. Whichever you choose, stay consistent across the plan.

**Reuse an existing property before minting a near-duplicate.** Recon often turns up a property that already answers your question under a slightly different name — an existing `Search Result Count` when you were about to create `Suggestion Count`. Reuse it. Two properties measuring the same thing split analysis and are exactly the duplication recon exists to catch. Create a new one only when it genuinely measures something the existing property doesn't.

**Use `Current X` for at-the-time-of-event state** when there is a meaningful difference between in-the-moment state and persistent state. Example from the seed taxonomy: `Current Product List Filters`, `Current Product List Sorting`. This signals to the data consumer that this is an event-time snapshot.

**Do not share names between event and user properties.** They describe different things. Event properties are at-the-time-of-event values; user properties are latest known values. If both are useful, name the user property to indicate that (`Latest UTM Medium`).

**Three categories to think in:**
- **Event properties** describe the specific action (e.g. `Authentication Method`, `Game Mode`).
- **User properties** describe persistent state (e.g. `Subscription Status`, `User Name`).
- **System properties** are sent with every event and rarely change in-session (e.g. `Platform`, `App Version`, `Browser`).

**Use property constraints whenever the value space is finite.** Enums for `Authentication Method: ["Facebook", "Google", "Email"]`. Min and max for numeric values (`Search Result Position` minimum 1). Constraints prevent the "Android sends `facebook`, iOS sends `Facebook`, web sends `FB`" trap.

**Avoid Boolean properties for state that could plausibly grow past two values.** `Is Facebook Authenticated` will break the moment you add a third method. `Authentication Method` as a string scales. The seed taxonomy demonstrates this throughout: `Game Result` as a string instead of `Did Win` as a Boolean.

### Descriptions

**Every event and property in a proposal gets a description.**

**Describe when the event is sent, in language anyone can understand.** A good event description explains exactly *when* the event is sent, in plain words a product manager, a developer, and a marketer would all understand. Saying when it is sent is the whole point: it tells a developer precisely when to send the event (so platforms stay consistent) and tells an analyst what the data means.

The enemy is **implementation vocabulary, not the word "when".** Say when the event is sent in terms of what the *user* did, not how the system produced it. Drop the engineering framing — requests, responses, status codes, debounce, retries, "the client receives a successful response" — that's the part an analyst can't read and the most common reason a branch bounces in review.

- ❌ `Purchase Completed` — "Event sent when the client receives a successful response after the user completes a purchase." (The "when" is right; "client receives a successful response" is jargon only an engineer reads.)
- ✅ `Purchase Completed` — "Sent when a user successfully pays and their order is placed." (Says exactly when it is sent, and a developer, analyst, and marketer all understand it.)

If two platforms could send it on subtly different moments, disambiguate in plain language ("…when the order is confirmed, not when Pay is tapped"), not by describing the network call.

**Property descriptions clarify the value, not just the name.** "Which search result the user selected. 1 for the top search result, 2 for the one below, and so on."

**Write descriptions (and names) for the data consumer, not the implementation** — see the principle below.

### Write for the data consumer, not the implementation

Names and descriptions are read by analysts, PMs, and other data consumers who don't know — and shouldn't need to know — how the feature is built. Name and describe every item in the product's user-facing vocabulary, never the implementation's.

When designing from a spec or codebase, the jargon lives in the code and easily gets forwarded into names and descriptions. Watch for four kinds of leaked jargon:

- **Algorithm / model names** — the ranking method, scoring formula, or library name.
- **Internal field or column names** — a code identifier or DB column lifted straight into a property name.
- **Engineering status enums** — raw backend state values (e.g. `DEGRADED`, `FALLBACK`) copied verbatim.
- **Statistics / ops shorthand** — `p90`, `stddev`, "distribution", raw unit names.

A data consumer who meets one of these opens the item and asks "what does this word mean?" — exactly the review feedback that sends a branch back.

Example:

- ❌ `Ranker Confidence Logit` — "Normalized logit from the v2 scoring model."
- ✅ `Recommendation Strength` — "How strong a match this recommendation is for the user. Higher means a better fit."

Apply this:

- **Translate, don't transplant.** Map each internal concept to how a non-engineer would say it. Strip algorithm names, internal identifiers, status codes, and stats shorthand from names.
- **Describe the meaning, not the formula.** Say what the value tells the reader and which direction is good, not how it's computed.
- **Re-read as a stranger before saving.** Before `save_items`, read each name and description as someone with zero implementation knowledge. If a word only makes sense to someone who's read the code, rewrite it.

### A note on Boolean properties

Booleans are a trap in tracking plans. They feel natural for binary-looking actions, but most product state expands over time. Prefer strings with constraints; you can always add new allowed values without breaking existing data.

Renaming a Boolean to a two-value enum does not escape the trap — an enum whose only values are `Yes`/`No` (or `True`/`False`, `On`/`Off`) is a Boolean in disguise and inherits the same problem. The fix is to name the *dimension* the value lives on with values that carry product meaning: not `Requires Authentication: Yes / No`, but a `Payment Outcome` where `Requires Authentication` sits alongside the other ways a payment resolves. If a dimension genuinely only ever has two product-meaningful states, a two-value enum is fine — just make the values describe the states, not answer yes/no.

### Quick checklist when proposing an event

- Action-based name, not UI-based.
- Matches the pattern of neighboring events in the same category. (Local first, abstract convention second.)
- Has a description that says when the event is sent in plain language — no engineering jargon — so a product manager, developer, and marketer all understand it.
- Properties cover the question the data needs to answer.
- Property names match neighboring properties on the same event and across the plan.
- Property names are explicit, not ambiguous.
- Names and descriptions use the data consumer's vocabulary, not the implementation's (no algorithm/model names, internal field names, status enums, or stats shorthand).
- Constraints applied where the value space is finite.
- No Booleans for state that might grow.
- Belongs to a category that matches a funnel or product area.
- Either at the start, the end, or a meaningful milestone of a funnel. Not both random and orphaned.
- Every item the feature touches has its lifecycle listed (created, changed, archived or deleted, reused), and the verbs match the plan's.
- No value is sent from two different controls, and "where" and "what" are separate properties.
- Context properties describe the thing acted on, not the screen around it.
- The simplest shape was used: a value (including an explicit "none") before a variant, a variant before a sometimes-sent property.

---

## Cross-cutting policies

Always run Flow 1 (Start session) before any other workspace-scoped call. Every workspace-scoped tool needs `workspaceId`.

Resolve names to ids before writing. Never invent ids, branch names, or property names. If you have a name and not an id, call `get` or `search` first.

`search` has two modes in a single tool. Pass `query` for semantic mode (Flow 2). Omit `query` and pass structural filters for filter listing (Flow 4). Pick the mode from the user's phrasing.

Semantic search requires Smart Search to be enabled in the workspace. Detect this on first failure and fall back to exact-name `get`, with a one-line nudge about enabling Smart Search.

Journeys are read-only in the MCP (Flow 5): list and fetch them with `search` / `get` and `type: "journey"`; edits happen in the Avo web app.

Keep cross-MCP phrasing vendor-agnostic. Use "the connected data MCP" in user-facing messages.

---

## Gotchas

Agents over-request `code_snippets` when the user asked "what's on the branch." Prefer `implementation_guide` for review intent.

Agents try to call write tools on the `read` scope and get an auth error mid-conversation. Warn the user about the scope escalation prompt before calling the first write tool, not after the error.

Agents propose vendor-specific commands in Flow 12 ("run this Amplitude query") instead of asking the user what data MCP they have. Ask first, then act.

`save_items` returns ids you need for future cross-batch references (created entries echo your `tempId` next to the real id). Capture them in conversation state.

Agents put type-specific fields (`propertyType`, `properties`, `set`, …) directly on the item instead of inside `fields`, or use the old camelCase type names. Every item is `{op, type, id?, name?, tempId?, fields?}` with snake_case types; call `describe_tool` for the fields of a type and op.

The first call to a write tool of a session opens a browser. On a headless or automated setup this fails; surface the error rather than retrying.


---

## Reference

See `examples/seed-taxonomy-reference.json` for a slim, curated reference taxonomy showing every canonical pattern (eight events, two metrics, four categories). Use it as the default reference for design-data flows when nothing comparable exists in the plan yet.

For the canonical, always-current tool list, see the Avo Tools reference: https://www.avo.app/docs/reference/avo-mcp/tools
