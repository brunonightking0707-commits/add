# Elite European eFootball League — Season 04

A responsive, FotMob-inspired tournament website built from scratch with vanilla HTML, CSS and JavaScript.

## Run locally
Because the app fetches `data.json`, open it through a local web server rather than `file://`.

```bash
python -m http.server 8000
```
Then visit http://localhost:8000.

## Included
- Six clubs and six club logos
- 138 player entries and 138 portrait crops
- 12 manager entries and portrait crops
- All 30 fixtures in the supplied order and home/away orientation
- Club squad pages, fixtures, match centre, calculated league table, statistics, news and admin
- Local JSON persistence, JSON import/export, reset controls

## Important source-data notes
- The player names and roster order are transcribed from `Players and Manager List.txt`.
- Player and manager contact sheets were split into individual portrait files in visible reading order. Review the mapping in `data.json` if your source sheets use a different order from the roster list.
- The 12 manager portraits and names are included in the tournament managers directory. The source does not specify which manager belongs to which club, so club pages show “Manager not assigned” rather than inventing assignments.
- Player ages, player shirt numbers, match dates, actual results, trophies and transfer data were not supplied and are left blank/not asserted. Saves and clean sheets can be entered by an administrator.
- Goalkeeper names supplied in your message are included in each club roster: David Seaman, Lammens and Szczęsny, Diogo Costa, Iker Casillas, Courtois and Oliver Kahn.
- Match 25 venue is retained as supplied: “Emirates Stadiuen”.
- Squad role grouping follows the order of the supplied roster: first 10 forwards, next 5 midfielders, next 7 defenders, final goalkeeper(s). Please review if your intended positional mapping differs.

## Public Netlify deployment
This is a static website. Deploy the repository to Netlify and anyone with the public Netlify URL can open and browse it. No Supabase, Firebase, database, API key, or server is required.

Tournament edits made in the Admin screen are saved in that browser's local storage. They are not shared with other visitors or devices, and they do not modify the deployed site's source files. To publish shared changes without a backend, update `data.json` in GitHub and let Netlify redeploy.

## Admin
Open the Admin tab to:
- Save completed match scores and match dates
- Add goal and assist events
- Add player ratings
- Add match commentary
- Publish, edit and delete news
- Export/import tournament JSON
- Reset tournament state

There is no hard-coded admin password. The local admin screen is a convenience interface, not a secure public authentication boundary. Protect it behind Supabase Auth / server-side authorization before public deployment.


## Netlify + Git deployment
This repository is configured for Netlify with `netlify.toml` (publish directory `.` and no build command). Follow `DEPLOY_TO_NETLIFY.md` to push the project to GitHub and import that repository in Netlify.
