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

`get` looks up a single item by id or exact name. It supports `type` values `event`, `property`, `metric`, `category`, `property_bundle`, `source`, `destination`, `group_type`, `event_variant` (by the base event's id plus `variantId`; never by name), `journey` (by id), `workspace_config` (no id), `gateway`, and `branch` (`branchId` or `branchName`, plus `include`: `overview`, `all_changes`, `event_changes`, `property_changes`, `implementation_guide`, `code_snippets`, `audit`). Item types are snake_case; the camelCase spellings (`propertyBundle`, `groupType`, `eventVariant`, `workspaceConfig`) still work but are deprecated. Use `type: "workspace_config"` to retrieve the workspace's tracking plan audit rules — i.e. the workspace-wide event naming, property naming, casing, and validation rules — before proposing any new events or properties.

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

## What to read for each request

This file holds the design flow and the rules that apply to every request. The rest loads only when the request needs it:

- **Designing tracking** (a feature, a PRD, designs, "add tracking for"): Flow 7 below, and read `references/design-principles.md` in full before proposing anything.
- **Designing journey first** (the user wants the path mapped first, or shares screens, a Figma flow or an Avo journey for a multi-screen flow): read `references/journey-first.md` with Flow 7.
- **Anything else in Avo** (explore the plan, find an item by name or id, filtered lists, review a journey, small branch edits, prioritize, review or implement a branch, analyze data with another MCP, which tool to call): read `references/avo-flows.md` and follow the flow it names.

---

## Flow 7: Design data for a product update

Use for any request to create or design tracking in a workspace that already has a taxonomy; if it is empty or near-empty, use **data-designer-new-plan** (Flow 6). Typical prompts: "add tracking for the new onboarding flow", "design tracking for this PRD", "set up analytics for [feature]", "improve our tracking for [area]".

**The goal** is a proposal the team can put on a branch as it is: events and properties that answer the question the feature's data must answer, reuse what the plan already has, and read like the rest of the plan. Customers rarely give a clean brief ("create events for onboarding"), so a one-line prompt gets the same work as a full PRD.

**Inputs.** The context comes in any format: a PRD, a doc or wiki page, a sheet, Figma frames, screenshots, an Avo journey, or a sentence. Use designs or a journey when there are any; for a flow across several screens, or when the user wants the path first, see `references/journey-first.md`. When the prompt names a team design skill (a team's SKILL.md) and the file is missing, stop and ask once where it is. Do not design from another file in its place without saying so: the team's rules are what the design is checked against.

**What the proposal rests on, and why:**
- **A purpose.** Tracking designed to the feature rather than to a question ends up unused. If the problems, goals or target metrics are missing, ask ("What problems is this update solving? Which metrics should it move?") and wait when the user is there; otherwise state the purpose you are designing for.
- **The workspace.** `get { type: "workspace_config" }` returns the naming, casing and validation rules, including the enforced name structure and the allowed action words, and the workspace itself: its plan size, its sources (platform, language, how many events each sends, which destinations it sends to), its gateways (which sources feed them, and how each restyles or renames names for each destination), its destinations (the analytics tool each one is), its system properties and group types, what it takes from its organization's shared plan, where the plan is published, its stakeholders, and what a branch needs to merge. Fit proposals to them: put each new event on the sources it really fires from, named from that list; reuse a system property or a shared-plan item rather than adding one with the same meaning; and keep names within the limits of the analytics tools in use (Google Analytics 4 and Firebase Analytics take event and parameter names of at most 40 characters and user property names of at most 24, made of letters, digits and underscores, starting with a letter, and not one of their reserved names or prefixes: no `firebase_`, `google_` or `ga_` prefix, and no event they log themselves, such as `app_clear_data`, `first_open` or `session_start`), checked against the name each destination actually receives after a gateway restyles or renames it. Name the stakeholders the plan's owner rule asks for from the listed ones, and tell the user what review the branch will need to merge. When the plan size shows an empty or near-empty plan, use the data-designer-new-plan skill instead. Without the Avo MCP, or with an older one that lists no sources or destinations, get the same facts another way: the track calls in the code show the platforms, the analytics SDKs it loads show the tools, and otherwise ask the user once which platforms the feature ships on and which analytics tools receive it. The code doesn't show gateway renames, stakeholders or branch review rules: without them, ask the user whether a gateway changes names on the way and how (a prefix, a casing change, a rename), check the name each tool receives after that change, say the check is unverified when you can't learn the change, and leave stakeholders and the review a branch needs to the team rather than guessing them. Read the rules, and the team's design skill when there is one, before naming anything, and state the casing, structure, tense and word choice you will follow; if none are configured, say you are using Avo's default. Event names in a brief or a ticket are the author's intent, not final names: rename them to fit these rules and the plan's patterns, and say so.
- **The audit rules the design has to pass.** `workspace_config` also lists the workspace's event, property and gateway audit rules, each with a severity (Off, Warning or Enforce) and the point where Enforce blocks the branch. Naming is one of them. Design to pass every rule that is on, and say in the proposal how each one below is met, so the branch audit holds no surprises:
  - **PII declaration** (`piiDeclarationRequired`). When the rule is on and `workspace_config` lists PII types, every new property gets a PII state: `declared` with a PII type from `workspace_config`, or `notPii`. A name, an email, an id of a person, free text and a location are personal data until the owner says otherwise. When you cannot tell, ask; never leave it unset and never guess `notPii`. When the rule is Off, or `workspace_config` lists no PII types, do not set a PII state: a workspace whose plan has no PII refuses the whole `save_items` batch when one property carries one, `notPii` included. Name the properties that look like personal data in the proposal instead. When the rule is on with no PII types listed, also say there that the audit does not check PII until the team sets up PII types in Avo, and that these properties will need a PII state then.
  - **Property type** (`anyType`). Every new property gets a real type, never `any` and never left empty. Take the type from what the code sends, or from the plan's closest sibling property.
  - **Unique names** (`uniqueName`, for events and for properties). One name means one thing. Search for the name and its near spellings before creating, then reuse the item or pick another name.
  - **Property conflicts on an event** (`conflictsOnEvent`). Two properties with the same name and different definitions must not meet on one event. Before adding a property to an event, check the event's existing properties, its bundles and its system properties for that name.
  - **Gateway rules** (`requiredPropertyMet`, `contractBreakingField`, `dropRuleCanApply`, `ruleHasEffect`, `consistentAcrossInputs`), in workspaces with gateways. A plan change can break a gateway nobody touched. For every event or property you add, rename, retype, archive or take a value from, `get` each gateway its traffic passes (the Gateways section of `workspace_config` lists them and the sources that feed each; when that section is missing, list them with `search` and `itemType: "gateway"` before deciding there are none) and check: a property an output requires is still sent on every event its Require transformation covers, no two events and no two properties on one event leave under the same name after renames, every pinned value still fits its property's type and allowed values, every property still has at least one allowed value left to send, no two keys of one object property clash, each transformation still has something to act on and is not always overridden by a later one, the property a drop's condition reads still arrives on every event the drop covers (not dropped or archived before it; a condition that can match a missing property, such as "is not set" or "not one of", does not need it), every input still treats the item the same way, and no transformation changes a property bundle member on some events that carry the bundle and not on others. List in the proposal what must change on each gateway, next to the item that causes it.
- **Recon with both lenses.** A semantic `search` (by meaning) and a structural filter `search` (by `categories` / `sources` / `properties`, no `query`) surface different items; `get` the promising hits. Two items with one meaning split analysis, so reuse what exists. Do this even for a one-line prompt.
- **Recon by surface, not only by feature.** A feature's name rarely matches the events it should join. Also search for events on the same screen, the same toolbar, the same mode and the same object (in Avo's own plan, a new comment mode in the journey builder joins the builder's existing mode event, `Journey Hotkey Mode Activated`, not a new comment event). Every event found this way goes in the proposal under "Considered for reuse", with the reason for each one not reused. Semantic search can return an HTTP 500: retry with other words before concluding nothing exists.
- **How it is tracked today, from the code.** The plan says what exists; only the code says when it is sent. When a repo is available, find where every event you plan to reuse or extend is sent and write down which user actions send it today. Also read what the code puts in its name, email and id properties, and flag any property whose value holds different data than its name says (a display name property filled with the email is personal data under another name). When no repo is available, say the table is from the plan only.
- **Unmerged work.** Someone may have started this already. List open branches whose name or description matches the feature area (`list_branches` with `branchName` set to a word from the feature; it matches names only, so also read the descriptions of the branches it returns; a branch that matches only in its description is missed, and you do not fetch every branch to find it) and compare each with main: what shipped under another name, what is still missing. Ask the user once whether they have an older branch for this before designing.
- **The plan's own patterns** for names, properties and shapes, as `references/design-principles.md` ("Match existing patterns first") describes. Where several patterns exist, propose the most common and show the others. When nothing comparable exists, `examples/seed-taxonomy-reference.json` has naming, category and funnel patterns.

**Done when** the proposal has:
1. First, a short **How it is tracked today** table (event, the user actions that send it today, from the code or "plan only"), then **Considered for reuse** (each nearby event with its reason), then what to reuse and what to create, every new event in a category, each event tied to the question it answers.
2. **At least one metric you propose** (a conversion or drop-off funnel metric) for the problem the user named; propose it rather than ask which one matters.
3. The two review lists from `references/design-principles.md`, shown with it:
   - **Item lifecycle**: each item the feature touches, and whether it can be created, changed, archived or deleted, restored, or reused, checked in the product or code, or confirmed by the owner when the feature is not built yet.
   - **Control list**: every control and entry point on the screens in scope, with the event and value it sends. A value sent from two controls is split, unless they are two ways to do the same thing (a Close link and the Esc key) and the design says so; a control with no event is added or left out on purpose.
   Each event also passes "Pick the simplest shape" and "Context describes the thing acted on".
4. The last pass, done one new event at a time (the same six steps a team skill made by tracking-plan-patterns uses; with both skills, do it once):
   1. **Nearest existing event.** Write down the existing event closest to it: the same item, or the same kind of action on another item. Use its verb, shape and property pattern (ids, before and after, what-changed property), or give the reason in one line.
   2. **Word check.** If the description says what one of the plan's action words means ("gone for good", "a flow began", "goes out to a person"), the name uses that word. A button label is not a reason for a new verb.
   3. **Field, flow or item.** A field of an existing item is a new value on that item's update event. A flow is a start and finish pair. A new item gets its own lifecycle events. When two fit, copy the nearest existing event.
   4. **Two rows, one event.** Control list rows that send the same event with the same values get a value that tells them apart, or a reason nobody needs to.
   5. **Rules not followed.** Every plan or team rule the design does not follow is listed with its reason at the top of the open questions. The proposal shows the version that follows the rule and offers the other as an option.
   6. **Item ids.** Every new event, and every reused event sent for a new moment, that is about a stored item sends that item's id, and its parent's id when the item lives inside another one. This includes events about time spent on an item (a session, a timer, a playback) and events where the item is only the context. If the nearest existing event leaves the id off, say so in one line instead of copying the gap.

5. **Open questions after the design, then the decisions.** The owner sees the design (items 1 to 3) before the questions about it, so each question points at something already on the page. Every rule not followed (last pass, step 5) is always listed, in full, and so is every question a team skill says to always ask (personal data and conversions, in skills made by tracking-plan-patterns). Besides those, at most three other questions, each a decision only the owner can make, each with your recommendation. Before listing a question, try to answer it from the plan or the code. Everything else is written after the open questions as a decision you made, with its reason, so the owner can overrule it.

End by asking whether the user has questions about the decisions, wants changes, or wants a branch. Answer questions with the reasoning, fold in changes, and ask again.

**Creating the branch** (these steps are in order):
1. `workflow` with `action: create_branch` → returns `branchId`.
2. `describe_tool(tool:"save_items", type:"<type>", op:"create")` for each type you are about to write, then `save_items` (batch, max 50 items) with the planned events, properties, variants and metrics as `{op, type, name, tempId?, fields}` items, plus `op: "update"` items (with the item's id) for reused items that change, such as a new allowed value on an existing property; describe the `update` fields of those types too. Use `tempId` for forward references inside the batch.
3. Read the branch back (`get` with `type: "branch"`, `include: ["overview", "all_changes", "audit"]`; `include` replaces the default, so name `audit` or no audit comes back) and each new event: confirm its sources and destinations (new events on a source get that source's default destinations) and report the branch's audit result: each issue the branch adds, its rule and severity, and for every one that is Enforce, the fix. Fix what the design caused (a missing PII state, an `any` type, a name clash, a gateway finding) and read the audit again before you call the branch ready. If the audit comes back unavailable, or as counts with no individual issues, say the audit is unverified, give the counts you got, and tell the user to open the branch's audit in the Avo app before review. The write gotchas are in `references/avo-flows.md` ("Avo MCP write notes").
4. Return a summary with a link to the branch, recommend reviewing it, and ask whether they want it set to "ready for review" with reviewers. The user does that in the Avo app.

**Hand-off to code.** Ask whether the user wants the branch implemented in code now; approving the Avo branch is not a yes to that. If they do, hand off with Flow 11 ("Implement a branch") in `references/avo-flows.md`, once per source. It covers sources that use Avo Codegen and sources that do not, the test table, and merging the Avo branch before the code ships.

---

## Writing to a branch

Writes always happen on a branch. Never on main. The MCP never merges; merge stays in the Avo web app.

The first write tool call in a session triggers a scope escalation browser prompt (read → write). Warn the user once before that call, not after an auth error, then proceed. On a headless or automated setup the browser can't open: surface the error rather than retrying.

Before the first `save_items` write of a type in a session, call `describe_tool(tool:"save_items", type:"<type>", op:"<op>")` and put the type-specific fields inside the item's `fields` object (see the item shape above). A validation error repeats the fields the type accepts — read it and retry rather than guessing.

Use `tempId` to cross-reference newly-created items inside a single `save_items` batch. A new property gets `tempId: "prop_new_1"`; a new event references it in its `fields.properties` list as `"$tmp:prop_new_1"`. `tempId` only works within one batch (max 50 items); across batches, use the real id returned from the previous call.

Batch writes: one `save_items` call with twenty items rather than twenty calls.

`op: update` on a property modifies it everywhere it is used, not just on one event. If the user means "change this on one event only", they likely want an event-scoped override, not a property edit. Confirm before running destructive-sounding changes.

After any write, always link the user to the branch in the Avo web app and remind them that merge is a human step.

---

## Cross-cutting policies

Always run Flow 1 (Start session) before any other workspace-scoped call. Every workspace-scoped tool needs `workspaceId`.

Resolve names to ids before writing. Never invent ids, branch names, or property names. If you have a name and not an id, call `get` or `search` first.

`search` has two modes in a single tool. Pass `query` for semantic mode (Flow 2). Omit `query` and pass structural filters for filter listing (Flow 4). Pick the mode from the user's phrasing.

Semantic search requires Smart Search to be enabled in the workspace. Detect this on first failure and fall back to exact-name `get`, with a one-line nudge about enabling Smart Search.

Journeys are read-only in the MCP (Flow 5): list and fetch them with `search` / `get` and `type: "journey"`; edits happen in the Avo web app, which can import a journey from Figma and whose AI can create the triggers. To design journey first, read `references/journey-first.md`. Other flows (Flow 2 to 5, 8 to 12) are in `references/avo-flows.md`.

Keep cross-MCP phrasing vendor-agnostic. Use "the connected data MCP" in user-facing messages.

---

## Gotchas

Agents over-request `code_snippets` when the user asked "what's on the branch." Prefer `implementation_guide` for review intent.

Agents propose vendor-specific commands in Flow 12 ("run this Amplitude query") instead of asking the user what data MCP they have. Ask first, then act.

`save_items` returns ids you need for future cross-batch references (created entries echo your `tempId` next to the real id). Capture them in conversation state.

Agents put type-specific fields (`propertyType`, `properties`, `set`, …) directly on the item instead of inside `fields`, or use the old camelCase type names. Every item is `{op, type, id?, name?, tempId?, fields?}` with snake_case types; call `describe_tool` for the fields of a type and op.


---

## Reference

See `examples/seed-taxonomy-reference.json` for a slim, curated reference taxonomy showing every canonical pattern (eight events, two metrics, four categories). Use it as the default reference for design-data flows when nothing comparable exists in the plan yet.

For the canonical, always-current tool list, see the Avo Tools reference: https://www.avo.app/docs/reference/avo-mcp/tools
