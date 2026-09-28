# Roadmap: Winter 2026/27

Synthesised from John's roadmap (26 Sep 2026), Derek's newbie review (26 Sep 2026) and the ideas list. Dates were agreed on 28 Sep 2026. Old roadmaps and issue #90 are superseded by this page.

## Vision
BasinWx puts Uintah Basin air-quality data in front of the public at basinwx.com. New features go live on basinwx.dev first and reach basinwx.com only when they are finished. The site is growing beyond air quality (roads, weather, sports, aviation and more) under Bingham Research Center branding, with USU kept subtle.

## Dates
All four are [milestones](https://github.com/Bingham-Research-Center/ubair-website/milestones) on GitHub. Every open issue has one.

| Date | Milestone | What it means |
|---|---|---|
| 1 Nov 2026 | [v1.6.0 Beta relaunch](https://github.com/Bingham-Research-Center/ubair-website/milestone/5) | Stable `.com`, a demo, a local press release |
| 1 Dec 2026 | [v2.0.0 Ozone season open](https://github.com/Bingham-Research-Center/ubair-website/milestone/6) | Full release. Ozone Alert season starts |
| 15 Jan 2027 | [Mid-season checkpoint](https://github.com/Bingham-Research-Center/ubair-website/milestone/7) | Review: Ozone Alert stats, Clyfar verification, uptime, hours |
| 15 Mar 2027 | [Season close](https://github.com/Bingham-Research-Center/ubair-website/milestone/8) | Retrospective and the non-winter roadmap |

After 15 Mar 2027 the focus moves to non-winter products. What that means is to be confirmed.

**The rule:** `.com` shows only finished things. `.dev` shows everything else. Anything "coming soon" stays on `.dev` until it is done.

## What the Nov 1 beta fixes
Must-haves for Nov 1, as three epics: [No dead ends on basinwx.com](https://github.com/Bingham-Research-Center/ubair-website/issues/271), [Live AQ map fixes](https://github.com/Bingham-Research-Center/ubair-website/issues/272), and [2026 disclaimers, acknowledgements, mobile nav](https://github.com/Bingham-Research-Center/ubair-website/issues/273). Homepage v2, Clyfar tabs, the Ozone Alert redesign and roads containment are Dec 1 or later.

From Derek's newbie review, 26 Sep 2026:
- The "See full outlook" tile on the homepage changes the cursor but does nothing when clicked.
- The two dropdowns at the bottom of the sidebar open on hover. They should open on click.
- The air-quality legend on the live map is a PNG and the text is too small to read the ranges.
- Blue dots on the live map are not explained. No ozone data, or zero ppb?
- "Coming soon" pages are on `.com`. They belong on `.dev` until done.
- The road weather page is very long. More of it should live inside the map.

Also from the review, for Dec 1 and later: the previous-outlooks list on the Ozone Alert page has its own scroll bar, that page looks plain, the site reads as a USU template, and the hover pop-out on tiles has become a cliche.

## Goals by area
Each heading links to that area's open issues. Big items are [epics](https://github.com/Bingham-Research-Center/ubair-website/issues?q=is%3Aissue+is%3Aopen+label%3Atype%3Aepic) with sub-issues. You take the sub-issues, not the epic.

### [Homepage](https://github.com/Bingham-Research-Center/ubair-website/issues?q=is%3Aissue+is%3Aopen+label%3Aarea%3Ahomepage) (John + Derek)
A clear introduction at the top, then a dashboard: AQ traffic lights with an Ozone Alert click-through, weather and hazards, a live-map click-through, and AI summaries in tabs (Current, AI Summary, Weather). Navigation that works on mobile. Nov 1 fixes the dead tile. Epic [Homepage dashboard v2](https://github.com/Bingham-Research-Center/ubair-website/issues/274) is Dec 1: Derek wireframes it first, Quinten builds the tabs from live observations and `llm_outlooks`.

### [Ozone Alert](https://github.com/Bingham-Research-Center/ubair-website/issues?q=is%3Aissue+is%3Aopen+label%3Aarea%3Aozone-alert) + [Live AQ map](https://github.com/Bingham-Research-Center/ubair-website/issues?q=is%3Aissue+is%3Aopen+label%3Aarea%3Alive-map) (core focus)
This is the reason the site exists. Ozone Alert must work as a quick look from the homepage, with live and archived outlook text, Clyfar guidance, and a preview of any issued alert. The live map must be fact-checked and complete, with an AQ/weather toggle and clear credit to the station networks and Synoptic. Epic [Live AQ map fixes](https://github.com/Bingham-Research-Center/ubair-website/issues/272) (Nov 1): an HTML legend replaces the PNG, blue dots are explained, the colour scale stops skipping yellow, markers match the homepage. Epic [Ozone Alert page redesign](https://github.com/Bingham-Research-Center/ubair-website/issues/276) (Dec 1): remove the inner scroll, then a visual refresh from Derek's mockup.

### [Clyfar](https://github.com/Bingham-Research-Center/ubair-website/issues?q=is%3Aissue+is%3Aopen+label%3Aarea%3Aclyfar) (John)
Three audience tabs, laid out by Derek: **Public** (plain values such as the 10th, 50th and 90th percentiles), **Industry** (risk and ensemble clusters), **Researchers** (possibilities and the full ensemble). An AI overview at each level. A guide to interpreting the output, with a link to the BRC fact-sheet PDF. Epic [Clyfar audience tabs + percentiles](https://github.com/Bingham-Research-Center/ubair-website/issues/275) (Dec 1). The percentile data needs a decision on the brc-tools side first.

### [Road Weather](https://github.com/Bingham-Research-Center/ubair-website/issues?q=is%3Aissue+is%3Aopen+label%3Aarea%3Aroads) (Michael)
A shorter page: more of the information moves inside the map panels. Experimental mode becomes an explicit, labelled toggle rather than a hidden one. A clear walkthrough (Derek), and links to the fact sheet and update notes. Road data comes from UDOT and is advisory only. Epic [Roads containment + experimental toggle](https://github.com/Bingham-Research-Center/ubair-website/issues/277) (Dec 1). The mobile legend fix is Nov 1.

### [Weather forecasts](https://github.com/Bingham-Research-Center/ubair-website/issues?q=is%3Aissue+is%3Aopen+label%3Aarea%3Aweather)
Basin-specific weather, separate from air quality and roads. The **Winter** tab (Nov to Mar) comes first: precipitation amount and type. Transition, summer and fall tabs come later. Epic [Basin weather: Winter tab](https://github.com/Bingham-Research-Center/ubair-website/issues/278) (Dec 1) still needs a decision on data. The weather page's mobile overflow is fixed for Nov 1. Point forecasts, machine learning and a local WRF run are ideas, not scheduled work.

### [Sports](https://github.com/Bingham-Research-Center/ubair-website/issues?q=is%3Aissue+is%3Aopen+label%3Aarea%3Asports) (Quinten)
Where games are happening in the Basin, a prediction game with credits (and the maths behind it), stats that use HRRR (drift on a baseball, for example), and special guests such as the Super Bowl. The open sports issues sit on the Jan 15 checkpoint.

### Later: [Aviation](https://github.com/Bingham-Research-Center/ubair-website/issues?q=is%3Aissue+is%3Aopen+label%3Aarea%3Aaviation), [Agriculture](https://github.com/Bingham-Research-Center/ubair-website/issues?q=is%3Aissue+is%3Aopen+label%3Aarea%3Aagriculture), [On the Water](https://github.com/Bingham-Research-Center/ubair-website/issues?q=is%3Aissue+is%3Aopen+label%3Aarea%3Awater), What's On, [About / Services](https://github.com/Bingham-Research-Center/ubair-website/issues?q=is%3Aissue+is%3Aopen+label%3Aarea%3Aabout)
Aviation: crosswinds at each airport from HRRR, then vertical profiles. Epic [Aviation tab 1: crosswinds](https://github.com/Bingham-Research-Center/ubair-website/issues/279) is blocked on the KVEL cron on notchpeak1. Agriculture: historical and predicted first and last frost, soil temperature and moisture. On the Water: lake levels for Steinaker, Starvation and others, once we know what data exists. What's On: weather crossed with local events. About: a "Services offered" section, case studies and a gallery (Derek and Megan), aimed at Jan 15. Until any of these has a milestone, the ideas live in [Discussions › Ideas](https://github.com/Bingham-Research-Center/ubair-website/discussions/categories/ideas), one thread per area.

### [Visual overhaul](https://github.com/Bingham-Research-Center/ubair-website/issues?q=is%3Aissue+is%3Aopen+label%3Atype%3Adesign) (Derek + Quinten)
BRC-first branding, USU subtle: the site should not read as a USU page or as a default Node template. Replace the hover pop-out on tiles with an agreed interaction that keeps the site feeling alive. Derek designs, Quinten implements. CSS consolidation from about 30 files to 12 or fewer, with one hover token, follows the homepage wireframe. The moodboard is a thread in Ideas.

### [Chores](https://github.com/Bingham-Research-Center/ubair-website/issues?q=is%3Aissue+is%3Aopen+label%3Atype%3Achore)
Nov 1, epic [2026 disclaimers, acknowledgements, mobile nav](https://github.com/Bingham-Research-Center/ubair-website/issues/273): disclaimer copy dated 2026 from one constant, an acknowledgements page (station networks, Synoptic, UDOT, NOAA, funders), and a mobile navigation drawer at 375 px. Dec 1: a retention policy for `/api/static` on both boxes, dead-file cleanup, a shared unit-conversion helper, tests for untested modules, and the favicon/logo tidy. Chores with tests are labelled `copilot-ok` and may go to the Copilot coding agent.
