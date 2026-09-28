# How we work

The short version: branch from `dev`, open a PR into `dev`, get it reviewed, John merges. Everything else on this page is detail.

## Branches
| Branch | Runs on | What it is |
|---|---|---|
| `dev` | www.basinwx.dev | Rehearsal site. Same live data as `.com`. Where demos happen. |
| `ops` | www.basinwx.com | Production. Finished things only. |
| `main` | nothing | Mirror of each release. |

Never push directly to `dev`, `ops` or `main`. Every change is a PR into `dev`. Your PR never targets `ops` or `main`; reaching `.com` is a release-train matter (below).

## Review chain
1. You open a PR into `dev`. The template has the checklist from [[Definition of Done|Definition-of-Done]]. Say which issue it closes.
2. Copilot reviews it automatically. Resolve every thread it opens (fix it or reply why not). Unresolved threads block the merge.
3. If the PR touches pages, CSS, partials or images, it gets the `needs-ux-review` label and Derek is asked to review by eye on the preview at 375 px and desktop. His approval counts toward the merge rule. Derek's own PRs are reviewed by John.
4. John merges. Nobody self-merges.

## Previews
Every branch can run at its own address, `<name>.basinwx.dev`, beside the main dev site. Recipe: [docs/howto/preview-a-branch.md](https://github.com/Bingham-Research-Center/ubair-website/blob/dev/docs/howto/preview-a-branch.md). You need SSH access to the dev box as `deploy` and a line in `preview-apps.json`; ask John for both once. Previews run with `PREVIEW_MODE=true` so background jobs do not run twice. Put the preview URL in the PR.

## The squash-merge trap
PRs land in `dev` as squashes, so the commits on your branch never become part of `dev`'s history. Always branch from `origin/dev`, never from another PR's branch: a branch stacked on someone else's PR will conflict the moment that PR merges. If your branch has gone stale, rebuild it instead of merging: `git checkout -B <branch> origin/dev && git cherry-pick <your commits>`, then force-push your own branch only. Never force-push anything you did not create.

## Release train
`dev` always carries the next version as `X.Y.Z-dev`. `ops` ships a clean `X.Y.Z` with a `vX.Y.Z` tag, so the two sites never report the same version at `/api/health`. A release is: strip the `-dev` suffix on `dev`, merge `dev` into `ops`, tag `ops`, merge `ops` into `main`, then reopen `dev` at the next `-dev`. John runs this. Details and reasons: [DEPLOYMENT.md §7a](https://github.com/Bingham-Research-Center/ubair-website/blob/dev/docs/DEPLOYMENT.md#7a-reading-the-devops-split).

## Where things live
| Thing | Home |
|---|---|
| Committed work | [Issues](https://github.com/Bingham-Research-Center/ubair-website/issues) in `ubair-website` (plus `jrl-ac` for Derek's outreach work) |
| Dates | The four [milestones](https://github.com/Bingham-Research-Center/ubair-website/milestones) |
| Day to day | The [Project board](https://github.com/orgs/Bingham-Research-Center/projects). Assignee is the lane; the area-to-person map is on [[Home]] |
| Ideas and wishlists | [Discussions › Ideas](https://github.com/Bingham-Research-Center/ubair-website/discussions/categories/ideas), one thread per area |
| Start here / handover | One pinned thread in [Discussions › Announcements](https://github.com/Bingham-Research-Center/ubair-website/discussions/categories/announcements). The latest post is always at the top |
| Human docs | This wiki |
| Agent and runbook docs | `docs/` in the repo and `CLAUDE.md` |
| People, hours, rules | `brc-knowledge` (private) |
| Releases | A GitHub release on every `vX.Y.Z` tag from v1.6.0 on |

## Comment cadence
Two posts land in the Start-here thread on weekdays, both automatic: the day's plan at 07:00 MT and the handover at 14:30 MT. They read the board and the day's issue comments, so what you write on your issue is what the team sees. At the end of every shift, comment on your issue: what you did, what is next, the preview URL if there is one. Derek's last comment is Quinten's start.

## Units
Observations are raw SI (Celsius, m/s, Pascals). Convert only for display, reading `observations._units`. See [[Glossary]].
