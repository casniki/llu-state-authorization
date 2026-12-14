# LLU State Authorization Tracker

A public, state-by-state view of where Loma Linda University stands on
authorization to deliver online programs to residents of each U.S. state and
territory. California is not a member of SARA, so LLU must satisfy each
state's own rules for out-of-state, non-SARA institutions.

Maintained by the Office of Educational Effectiveness (OEE), which makes
LLU's state authorization determinations and publishes the official list at
https://llu.edu/academics/office-provost/departments-and-divisions/educational-effectiveness/llu-distance-education/llu-state-authorization

## What the page shows

- A tile map of the U.S. colored by LLU's status in each state:
  Authorized, No action needed, Of interest, Lapsed, Not authorized, Home state.
- For a selected state: whether the state regulates online-only delivery by a
  non-SARA out-of-state institution, the agency and contact, the legal basis,
  fees, renewal cadence, bond requirements, other physical-presence triggers,
  notes, the source checked, and when it was verified.
- A sortable table of every jurisdiction and a CSV export.

## Two different claims, kept separate

1. **What the state requires.** Verified from the state agency's own page
   ("Agency-verified") or from the state's entry in the NC-SARA State
   Authorization Guide ("NC-SARA guide", with the guide's "responses last
   confirmed" date). Rows marked "Not yet verified" carry only the agency
   link and still need research.
2. **What LLU holds.** Seeded from OEE's published list. Confirm against OEE
   records before relying on it.

## Files

| File | Purpose |
|---|---|
| `index.html` | The page. Reads `data.json` on load. No build step. |
| `data.json` | One object per state or territory. This is the only file that changes in normal maintenance. |
| `.nojekyll` | Tells GitHub Pages to serve files as-is. |
| `CNAME` | Optional. Create it containing the custom hostname (for example `stateauth.lluh.us`) once DNS is set. |
| `SETUP.md` | Step-by-step instructions for creating the repo and enabling Pages. |

## Updating the data

Edit `data.json` and commit. Each row:

```json
{
  "code": "MD", "name": "Maryland", "row": 4, "col": 8,
  "status": "interest",            // authorized | exempt | interest | lapsed | none | home
  "regulates": "Yes",              // Yes | No | Unverified  (regulates online-only delivery?)
  "level": "agency",               // agency | guide | unverified
  "verified": "2026-12-13",
  "agency": "...", "contact": "...", "basis": "...", "fees": "...",
  "renewal": "...", "bond": "...", "triggers": "...", "source": "https://...",
  "notes": "..."
}
```

`row` and `col` place the tile on the map grid (11 columns; rows 0 to 7 are
states and DC, row 8 is territories). Leave them alone unless adding a
jurisdiction.

Suggested cadence: quarterly, walk the NC-SARA State Authorization Guide
(https://nc-sara.org/guide/state-authorization-guide/) and each agency page
for the states LLU holds or is pursuing, update `verified`, and log any rule
change in `notes`.

## Disclaimer

This page summarizes public regulatory information for planning purposes. It
is not legal advice. State requirements change; confirm with the state
agency before enrolling residents of any state not shown as authorized.
