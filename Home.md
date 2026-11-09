# BasinWx: how we work

This is the whole wiki. Agent and deployment docs live in [`docs/`](https://github.com/Bingham-Research-Center/ubair-website/tree/dev/docs) in the repo.

## What do I work on?
- **The beta list:** [v1.6.0 Beta relaunch](https://github.com/Bingham-Research-Center/ubair-website/milestone/5), due Sat 15 Nov 2026. After that, [v2.0.0 Ozone season open](https://github.com/Bingham-Research-Center/ubair-website/milestone/6), due 1 Dec 2026.
- **Your items:** [issues assigned to you](https://github.com/Bingham-Research-Center/ubair-website/issues/assigned/@me). Nothing assigned? Take an unassigned issue from the beta list in your area and assign yourself.
- **An idea that is not scheduled** goes in the [Ideas parking lot](https://github.com/Bingham-Research-Center/ubair-website/discussions/342), not a new issue.

## How a change reaches the site
1. Branch from `dev`:
   ```bash
   git fetch origin && git checkout -b feature/<you>-<slug> origin/dev
   ```
2. Make the change, run `npm test`, push, and open a PR into `dev` that says `Closes #N`.
3. Copilot reviews the PR automatically. Resolve each thread: fix it, or reply why not.
4. John merges, and John releases `dev` to basinwx.com.

Anything visual can run at its own address, `<name>.basinwx.dev`: see [preview-a-branch](https://github.com/Bingham-Research-Center/ubair-website/blob/dev/docs/howto/preview-a-branch.md).

## Five rules
- Never push directly to `dev`, `ops` or `main`. PRs only, and only into `dev`.
- Branch from `origin/dev`, never from someone else's PR branch.
- basinwx.com shows only finished things. Unfinished pages show on basinwx.dev only.
- Observations are raw SI (Celsius, m/s, Pascals). Convert only for display.
- When you stop for the day, comment on your issue: what you did and what is next. Stuck for 30 minutes? Say what you tried, in the same place.

## Who does what
| Person | Areas |
|---|---|
| John ([@johnrobertlawson](https://github.com/johnrobertlawson)) | merges, releases, decisions; Clyfar, Ozone Alert, weather |
| Quinten ([@QuintenBaldwin](https://github.com/QuintenBaldwin)) | navigation, live map, sports, weather pages |
| Michael ([@MichaelJosephDavies](https://github.com/MichaelJosephDavies)) | roads, ops |
| Derek ([@dmeanea123](https://github.com/dmeanea123)) | design, worked out together in group sessions |
| Copilot coding agent | chores labelled `copilot-ok` |
