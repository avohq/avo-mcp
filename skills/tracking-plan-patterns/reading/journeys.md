# Reading journeys and screen flows

Avo journeys (`search` with `itemType: "journey"` and no query, following every `nextPageToken` with the same parameters, then `get` each; for a branch, pass its id as `branch` to `search` and as `branchId` to `get`), Figma or Miro flows, screenshots with notes, a journey table in a doc or sheet. Per screen: what the user can do, which event each step sends with which property conditions, and where it leads.

Journeys show where each event fires. Use them for the screen and control patterns in step 2, and report as breaks: journeys with no steps, steps that send no event, and property conditions that don't fit the screen they sit on (a cart step whose condition expects the product page).
