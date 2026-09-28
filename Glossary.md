# Glossary

One line each. If a word you meet is missing, add it.

- **ops / dev / main**: the three protected branches. `ops` is what basinwx.com runs, `dev` is what basinwx.dev runs, `main` mirrors each release. Nobody pushes to them directly.
- **`.com` / `.dev` / `<name>.basinwx.dev`**: www.basinwx.com is production and shows finished things only; www.basinwx.dev is the rehearsal site with the same live data; `<name>.basinwx.dev` is a preview of one branch.
- **Ozone Alert**: the winter ozone outlook service. Human-written outlooks appear on the Ozone Alert page during the season, which opens on 1 Dec 2026 and closes in mid-March.
- **Clyfar**: the in-house ensemble ozone model (Welsh for "wise"). Its guidance feeds the Ozone Alert outlooks and has its own page.
- **CHPC / notchpeak1**: the University of Utah's Center for High Performance Computing. `notchpeak1` is the CHPC login node whose cron jobs push data to both sites.
- **brc-tools**: the Python repo that runs on CHPC, fetches and processes the data, and uploads it to `/api/upload/:dataType`. It owns the data contract.
- **Synoptic**: Synoptic Data, the API that supplies most of the live station observations on the site.
- **HRRR**: NOAA's High-Resolution Rapid Refresh, a 3 km weather model updated hourly. Source of the weather forecast layers.
- **GEFS**: NOAA's Global Ensemble Forecast System. Clyfar runs once per GEFS cycle (00, 06, 12 and 18 UTC).
- **UDOT**: Utah Department of Transportation. Source of the road weather and camera data. Advisory only.
- **KVEL**: the airport code for Vernal Regional Airport. The first aviation product (crosswinds) waits on a KVEL data job on notchpeak1.
- **outlook vs llm_outlook**: an `outlook` is a human-written markdown outlook uploaded by hand; an `llm_outlook` is an AI-generated PDF produced with each Clyfar cycle in season. They are separate upload types.
- **PREVIEW_MODE**: an environment flag set to `true` on preview apps so background jobs (UDOT polling, report emails) do not run twice and burn upstream quotas.
- **DATA_MANIFEST.json**: the pinned contract for the shape of forecast data. brc-tools owns it; `/api/health` reports its version so producers can check before uploading.
- **raw SI**: observations arrive in SI units (Celsius, m/s, Pascals) and stay that way in the data layer. Convert only when displaying, reading `observations._units`.
- **student-ready**: the label John adds when an issue has success criteria a reviewer can check, an estimate of 8 h or less, named files, and a milestone. Only these reach the Ready column.
- **copilot-ok**: the label for chores with tests that the Copilot coding agent may take on its own.
- **epic**: an issue bigger than 8 h, labelled `type:epic` and split into sub-issues. You take the sub-issues, not the epic.
