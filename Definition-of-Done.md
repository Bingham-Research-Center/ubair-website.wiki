# Definition of Done

Copied from the plan agreed on 28 Sep 2026. The same text sits in the PR template. JRL means John.

## 2a. Definition of done: dev task
- Branch from `origin/dev`, one concern, PR into `dev` with `Closes #N`; acceptance criteria named in the PR.
- `npm test` green locally and in CI; new behaviour has a test where testable (`server/`, pure `public/js` functions).
- Checked at 375 px and desktop; screenshots in the PR for anything visual.
- Observations stay raw SI; conversion only at the display layer, reading `_units`.
- Preview URL in the PR if visible (`scripts/manage-previews.sh` → `<name>.basinwx.dev`).
- Copilot review threads resolved; no new console errors.
- Nothing "coming soon" reaches `ops` without the dev-only gate.
- Closing comment on the issue: what changed, what is left, anything surprising.

## 2b. Definition of done: UX/design task (Derek's lane)
- Deliverable is an artefact: mockup/PNG/Figma link, copy, or a CSS PR; says which.
- Reviewed by eye on the preview at 375 px and desktop (Derek reviews Quinten's; JRL reviews Derek's).
- BRC-first branding, USU subtle; no hover-only interactions; keyboard reachable; plain language; 2026 dates.
- Before/after screenshots posted; approving review left on the PR (counts toward the merge rule).

## 2c. `student-ready` (label allowed only when all true)
- "Success looks like" has ≥1 criterion a reviewer can verify without asking the author.
- Estimate ≤ 8 h; files/lines named or "explore first, 1 h cap"; milestone + `area:` + `type:` set.
- No `needs-decision` / `blocked`; says whether a preview and/or `needs-ux-review` is expected.

## 2d. Acceptance-criteria template
```
Success looks like:
- On <.com|.dev|preview> at <path>, a <user> can <action> and sees <result>.
- At 375px: <what must still work>.
- Test: `npm test` passes; <specific test or manual check>.
Not in scope: <one line>
```

## 2e. Board states
- **Backlog** (not ready)
- **Ready** (student-ready; take the top one in your area)
- **In progress** (assignee set; nudge after 5 working days silent)
- **In review** (PR open to dev, CI green, reviewer requested)
- **Done** (merged to `dev`; reaching `.com` is a release-train matter)

Only JRL moves Backlog → Ready.
