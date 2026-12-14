# Tracking design principles

Read in full before proposing any tracking.

Contents:
- Tracking design principles
  - Match existing patterns first
  - Naming convention
  - Event design
  - Item lifecycle and verbs
  - Pick the simplest shape
  - Granularity: one value per control
  - Sources and gateways
  - Keep the review out of the descriptions
  - Context describes the thing acted on
  - Property design
  - Descriptions
  - Write for the data consumer, not the implementation
  - A note on Boolean properties
  - Quick checklist when proposing an event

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

**A state that flips is one event.** For paired actions that move an item between two states (resolve and reopen, pin and unpin, mute and unmute), default to one event with a status property (`Comment Status Updated` with `Comment Status`: `Resolved`, `Open`), not two events. One event keeps the history of one item in one place and halves the names to maintain. Split only when the two sides carry different properties, and then prefer variants.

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

**Put "how it was started" on the outcome.** How the user began making something (keyboard shortcut, toolbar button, drag) is a property on the event for the thing that was created, reusing the plan's creation-method property if it has one (`Journey Item Creation Method`). Do not add a mode-activated or button-clicked event only to carry it. If the plan already sends a mode event for that key or toolbar (a hotkey mode), a new mode joins it with a new value; it does not get a second event.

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

When designing from a spec or codebase, the jargon lives in the code and easily gets forwarded into names and descriptions. Watch for five kinds of leaked jargon:

- **Algorithm / model names** — the ranking method, scoring formula, or library name.
- **Internal field or column names** — a code identifier or DB column lifted straight into a property name.
- **Engineering status enums** — raw backend state values (e.g. `DEGRADED`, `FALLBACK`) copied verbatim.
- **Statistics / ops shorthand** — `p90`, `stddev`, "distribution", raw unit names.
- **Implementation nouns**: words for how the product is built that users never see, such as `Thread` for the comments on a step. Use the word the user sees in the product (`Comment`), and keep the code's noun out of event names unless the product shows it.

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

