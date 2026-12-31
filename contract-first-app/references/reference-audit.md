# Audit against a reference

The reference is a demo, a design, a spreadsheet, a PDF or a running older system. Treat it as read-only. The audit itself changes nothing in the repository.

## 1. Inventory both sides

List every screen, state, control, figure and file format in the reference, then find its counterpart in the implementation. Include what is easy to miss: empty and first-run states, menus, exports, printed output, each role, each locale, narrow screens.

Done when every item of the reference has a counterpart or is marked missing. The home page alone is not an audit.

- Read the reference's source when it is available, and its formulas when it is a spreadsheet. Screenshots hide defaults and rules.
- For a running system, log in with the credentials the user names (usually environment variables), and keep them out of files, output and commits.
- Follow each figure on screen back to its computation. Same label, different quantity is the most valuable kind of finding.

## 2. Classify

| Class | Meaning |
|---|---|
| Wrong | Behaviour or a number differs, or a user gets stuck |
| Missing | In the reference only. Say whether the screen, the backend or both are absent |
| Extra | In the implementation only. Check the decision records before calling it a mistake |
| Deliberate | Differs because of a recorded decision |
| Reference quirk | Frame margins, sample data and shortcuts of the reference that should not be copied |

Also note defects found on the way, such as cost that grows with data, as their own group.

## 3. Report

Most serious first. For each finding: what the user sees, the cause with `file:line`, and what is wanted. State what was read, what was only skimmed and what was not run. End with the decisions that need the user, numbered.

For a long list, offer packages of related findings, with a recommended order.

## 4. Fix, once told to

- Backend parts that can wait get an endpoint without behaviour (see "Contract before behaviour" in `SKILL.md`), so screens are built against the real contract.
- When replacing a whole UI, build it beside the old one under a temporary path: components, then API, then compare every page with the reference, then swap and delete the old one in the same effort.
- When a default changes, keep golden tests valid by making them state the option they mean. Recompute expected figures only when the rule itself changed.
- Seed from the reference's data, then compare field by field for values left out.
- Compare again after the fix. Done when each finding is fixed, postponed by the user, or recorded as deliberate.
