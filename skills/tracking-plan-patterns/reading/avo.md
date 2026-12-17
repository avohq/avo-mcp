# Reading a plan in Avo

`list_workspaces`, and if there is more than one, ask which workspace to read; pass its `workspaceId` to every call. List every event, property and variant with a structural `search` (no query, an `itemType`, and a filter every item matches, such as `customField: {kind: "none"}` plus a second listing with `{kind: "any"}`; page with `pageToken`, repeating the workspace, `itemType`, filters, branch and `maxResults` on every page). `get` a sample of events with `includePropertyDetails: true`, and properties for their allowed values. From `get { type: "workspace_config" }` read only the naming and audit rules; it can be large. List metrics with a structural search on main (semantic search can return other branches' items). For downstream: `search` destinations, sources and gateways, and `get` each gateway for its inputs and transformations.

If the workspace has journeys, also read `reading/journeys.md`.
