# worlds-ui

**Job:** Worlds-specific UI components that two or more Worlds apps reuse, built only from [Desk](https://github.com/liberation-data/desk) components.

## Belongs here

A component particular to Worlds that more than one app uses: for example the approval card, the query result graph, the mention menu.

## Does not belong here

| If it is… | It goes in… |
|---|---|
| A general-purpose control (card, tabs, table, editor, markdown…) | Desk: file an issue at [liberation-data/desk](https://github.com/liberation-data/desk/issues) |
| A screen only one app uses | that app |
| API client, types or any non-UI code | [worlds-client](https://github.com/embabel-worlds/worlds-client) |

If a change would add a second job to this repo, it belongs somewhere else. Ask before adding it.

## Rules

- **Desk tokens only.** No palette, colours or CSS variables of our own. If a token is missing, ask Desk for it.
- **Built from Desk components.** Compose Desk's controls; don't redraw them.
- **Every component has a catalog entry**, showing each of its states in light and dark ([#1](https://github.com/embabel-worlds/worlds-ui/issues/1)).
- **[HIG.md](HIG.md)** adds Worlds rules on top of [Desk's HIG](https://github.com/liberation-data/desk/blob/main/HIG.md) and never overrides it. Where Desk has a rule, follow Desk.

## How to add a component

1. File an issue saying which apps will use it, and why Desk doesn't already cover it.
2. Build it from Desk components, with Desk tokens.
3. Add its catalog entry, with every state.
4. Run a HIG review (the `hig-review` skill) against Desk's HIG and this repo's HIG.md, and fix what it finds.
5. Open the PR.

## Status

Being set up, as the UI moves out of appliance-kit ([worlds-console#635](https://github.com/embabel-worlds/worlds-console/issues/635)).
