# Journey first

Some teams map the user's path before naming any event. Use this when the user asks to design the journey or flow first, shares screens, a Figma flow or an Avo journey, or the feature is a flow across several screens ("Map the journey for the new checkout first", "Here are the Figma screens for onboarding, what should we track?", "Add tracking to the Signup journey"). It is Flow 7 with the journey as its input; every rule of Flow 7 and of `references/design-principles.md` still applies.

**The goal** is a journey table the team can check against their screens, paste into a sheet, Confluence or a doc, and use to build the journey in Avo.

**Get the journey agreed before naming events.** Names chosen against a wrong path get redesigned, so this one step comes first. Lay out the screens in order; on each, every control and every system moment (load, toast, error, success) and where each leads. Take it from what the user gave: an existing Avo journey (list with `search` `itemType: "journey"`, then `get` it), Figma frames, screenshots, a doc, or a description. Mark what you inferred. Show it and get it confirmed, or state your reading when the user isn't there.

**Done when:**
- Each step has its event, chosen as Flow 7 chooses them (purpose, recon, reuse before adding, the plan's patterns, the review lists and the last pass), or says why it sends nothing.
- A journey is a layout, not a reason for new events. Each screen and step uses the plan's existing way of telling screens and steps apart (a shared screen-view event with a screen property, a shared interaction event with a value, the item's lifecycle events) and only gets an event of its own where the plan already names events per screen. A new screen is a new value, so the journey table's property conditions carry the difference.
- The proposal includes the journey table: screen | step (control or moment) | event | property conditions (the values that tell this step apart from others sending the same event) | leads to. It also serves as the control list and the test table.
- The new events, properties and metric are listed as in Flow 7.
- The user knows how it gets into Avo: the MCP creates the events and properties on a branch but cannot write journeys yet, so they import the journey from Figma into the Avo app (or build it there) and let the app's AI create the triggers, with the table as the guide. Once the branch has the events, the triggers can point at them.
