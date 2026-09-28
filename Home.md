# What do I do today?

Six steps. Two minutes. If none of them fits, ask in [Discussions › Q&A](https://github.com/Bingham-Research-Center/ubair-website/discussions/categories/q-a).

## 1. Read the Start-here post
Open the pinned [**Start here** thread](https://github.com/Bingham-Research-Center/ubair-website/discussions/257). The top of the thread is always the latest post: the day's plan at 07:00 MT and the handover at 14:30 MT.

## 2. Open your items
Go to the [Project boards](https://github.com/orgs/Bingham-Research-Center/projects), open **BasinWx Winter 2026/27**, and pick the view **My items**. Anything in **In progress** is yours to continue.

## 3. Nothing assigned? Take the top Ready item in your area
In the **Ready** column, take the top item labelled with one of your areas and assign yourself. Unassigned Ready items in your area are up for grabs.

| Person | Areas |
|---|---|
| Derek | design, about, nav-ux, homepage |
| Quinten | nav-ux, live-map, sports, weather |
| Michael | roads, ops |

## 4. Work on a branch, then open a PR into `dev`
```bash
git fetch origin && git checkout -b feature/<you>-<slug> origin/dev
# make your change
npm test
git push -u origin HEAD
gh pr create --base dev --fill
```
The PR template carries the checklist. Anything visual gets its own preview at `<name>.basinwx.dev`: follow [preview-a-branch](https://github.com/Bingham-Research-Center/ubair-website/blob/dev/docs/howto/preview-a-branch.md). "Finished" is defined in [[Definition of Done|Definition-of-Done]].

## 5. Stuck for more than 30 minutes?
Comment on the issue with what you tried, add the label `blocked`, and take the next Ready item. Nobody is expected to sit on a problem.

## 6. End of shift: leave a comment
On the issue you worked on, write three lines: what you did, what is next, and the preview URL if there is one. Derek's last comment is Quinten's start.

## Once only
Open the [Start-here thread](https://github.com/Bingham-Research-Center/ubair-website/discussions/257) and press **Subscribe** so the 07:00 and 14:30 posts reach you.

## Where things live
| Thing | Where |
|---|---|
| Tasks | [Issues](https://github.com/Bingham-Research-Center/ubair-website/issues) |
| The board | [Project: BasinWx Winter 2026/27](https://github.com/orgs/Bingham-Research-Center/projects) |
| Ideas not yet scheduled | [Discussions › Ideas](https://github.com/Bingham-Research-Center/ubair-website/discussions/categories/ideas) |
| How we work | This wiki. `docs/` in the repo is for agents and deployment only. |
