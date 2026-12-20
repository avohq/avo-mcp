# Avo MCP flows

Flows for working with an existing plan in Avo, other than designing tracking (that is Flow 7 in SKILL.md). Flow 1 (bootstrap) and the branch-writing rules are in SKILL.md.

Contents:
- Flow 2: Explore the tracking plan
- Flow 3: Find by exact name or ID
- Flow 4: Get a filtered list of items
- Flow 5: Review a journey
- Flow 8: Update a branch (small edits)
- Flow 9: Prioritize branches
- Flow 10: Review a branch
- Flow 11: Implement a branch
- Flow 12: Analyze data (cross-MCP)
- Avo MCP write notes
- Tool selection cheatsheet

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
3. Present the journey with its steps and the events and properties it references. Point out steps with no event, empty journeys, and property conditions that don't fit the screen they sit on. If no journey matches, fall back to matching metrics (`itemType: "metric"`), which often capture the same intent, and say so.
4. If the user wants to change the journey, tell them journeys are edited in the Avo web app; the MCP can only change the underlying events and properties on a branch.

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
5. `get` with `type: "branch"`, `branchId`, `include: ["code_snippets"]`, and `sourceId` for the requested source, so step 6 has the branch's changes for that source. One source at a time; this call is expensive. Then say what the code needs before it can use the new events, by how the source is implemented:
   - **The source uses Avo Codegen** (the repo's `avo.json` lists it): check whether the avo CLI is signed in where the code runs (`avo whoami`). If it is, run the pull (for example `avo pull --branch <branch name> <source name>`). If it is not, give the exact pull command, say who has to run it, and wait until they confirm it is done. Say plainly that code using the new events on this source is blocked until the pull is done, and do not start step 6 for this source before then.
   - **The source does not use Codegen, or the event is left out of Codegen on this source:** a pull brings nothing. Implement from the snippets.
6. Before the first commit, ask whether the user wants the changes committed or left as an uncommitted patch in the working tree. Agent implements the branch changes locally and, unless the user chose patch-only, commits them. Before calling it done, build a **test table** from the design's control list: one row per control or backend action, with the expected event and key property values. Test each row in the running app with the source's debugger (or the Avo Inspector stream), and check backend events in the server log. Each action should send the events and counts the design lists for it, no more (one user action, one event, unless the design says otherwise); record pass or fail per row, fix what fails and commit the fixes (patch-only: leave them uncommitted) before the next step. Patch-only: summarize the uncommitted changes (files touched) and the test table, skip step 7 (no commit, no push) and go to step 8. Otherwise, **do not push automatically.** Summarize what was committed (files touched, commit message) and ask the user to confirm before running `git push`.
7. Committed path only, on user confirmation: push to git, with the test table in the pull request. Peer review happens in the customer's git workflow.
8. Before the code ships (before or with the git merge, when a merge deploys): ask the user if they want to merge the Avo branch (only when all branches are fully implemented), or, on the committed path only (patch-only never asks to push), ask whether to push the source changes into a different branch to merge. Code that ships before the Avo merge makes Inspector flag the new events and properties. Provide the link to the diff view of the branch.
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
8. On approval: run Flow 7 from its start (team skill, recon, last pass), and ask for approval of the checked proposal before creating the branch.

Keep phrasing tool-agnostic. Refer to "the connected data MCP" in user-facing messages, not a specific vendor, so the same flow works regardless of stack.

---

## Avo MCP write notes

Gotchas from real branch writes. Check them before and after every `save_items` batch.

- **Event names are built from parts.** In a workspace with advanced naming (an enforced name structure in `workspace_config`), an event create needs `fields.nameComponents` as a list of `{componentName, componentValue}` matching that structure, not only `name`. In a workspace with simple naming, leave `nameComponents` out and pass `name`.
- **Categories and group types come second.** They can't be attached to an event created in the same batch: create first, then add them with `op: "update"` on the event's real id in a second batch. `addCategories` and `addGroupTypes` take names (or a `$tmp:` of a category created in the same batch), not ids.
- **Destinations come with the source.** A new event on a source gets that source's default destinations. Read the event back after creating it and confirm its destinations match the design (default reach, never-sent rules); fix any that don't.
- **Semantic search can fail.** `search` with `query` can return an HTTP 500. Retry with other words, or fall back to filter mode and `get` by exact name, before concluding an item doesn't exist.
- **Owners and stakeholders are workspace-wide.** Setting them applies to the whole workspace at once, not only to the branch. Never set them without the plan owner's word; leave the warning in the audit instead.
- **Read the branch back.** After writing, `get` the branch with `include: ["overview", "all_changes", "audit"]` (`include` replaces the default, so without `audit` no audit comes back) and report the audit result (errors and warnings) with the summary.

---

## Tool selection cheatsheet

When the user describes by **meaning** (a fuzzy concept, a feature, a goal): use `search` in semantic mode with `query`. This is Flow 2.

When the user names an **exact item** or pastes an id: use `get`. This is Flow 3.

When the user names a **structural relationship** ("events with property X", "metrics in category Y", "items mapped to Z"): use `search` in filter mode with no `query`. This is Flow 4.

When the user asks about a **branch by name**: use `list_branches` to resolve, then `get` with `type: "branch"` — `include: ["overview"]` for status and reviewers, `include: ["implementation_guide"]` for the diff.

Prefer `include: ["implementation_guide"]` over `include: ["code_snippets"]` for review intent. Snippets are expensive and rarely what review-mode users want.

Default branch for `get` is `main`. When inspecting items on a non-main branch, pass the branch explicitly.

When the user (or a flow) needs the workspace's **audit rules** (naming convention, casing, validation rules) or its sources, destinations and plan size — for example before proposing new events or properties in Flow 6 or Flow 7 — use `get` with `type: "workspace_config"`. This is the canonical way to retrieve them; there is no separate audit-rules tool.

---
