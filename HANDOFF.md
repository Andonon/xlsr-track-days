# XLSR Track Days: knowledge transfer

Handoff notes for Claude Code in VS Code. Current as of December 30, 2026.

**This file stays in the repo.** Troy decided this on December 30, 2026: it is the main knowledge page for the app. The repo is public, so don't add passwords or other secrets.

## What this is

Troy runs [XLSR.org](https://www.xlsr.org) (Xtreme Lean Sport Riders, a Pacific Northwest motorcycle group) on Google Sites. The Track Days page used an embedded Google Sheet that was too small, hard to navigate and couldn't be resized. This project replaces it with a custom page on GitHub Pages, embedded in the same Google Sites page.

| Item | Where |
|---|---|
| Live page | https://andonon.github.io/xlsr-track-days/ |
| Repo (public) | https://github.com/Andonon/xlsr-track-days |
| Google Sites page | https://www.xlsr.org/track-days-pnw |
| Local folder | `C:\TempDev\XLSR\xlsr-track-days` |

## Status

**Live**
- The calendar with 64 events, and the **Training and companies** tab with 19 entries from `resources.csv`. Pushed in `31f6a0a`.
- GitHub Pages publishes from `main`, folder `/(root)`.
- The **Open full page** link is commented out at Troy's request and saved for later. Pushed in `78cf963`, and the page works inside an iframe.
- Race highlighting and the **Races only** button. Pushed in `723f70e`.
- The page is embedded in Google Sites and the old sheet is gone (seen in the page source on December 30, 2026).
- For search: a clearer title and description, plus an intro line that links to XLSR.org.

**Next steps**
1. Improve search. In Google Sites, add a heading and plain text about the calendar above the embed. Add xlsr.org to Google Search Console. Get links from Meetup, WMRRA, OMRRA and the track day companies. Neither page came up in test searches on December 30, 2026.
2. Optional: add Jeffrey as a collaborator so he can edit the CSV files on github.com.
3. Optional: remove `preview.png` from the repo. Nothing uses it.

## Decisions to keep

- **No Google Sheets**, not even as a hidden data source.
- **The Google Sites page stays.** Its header, menu, banner, text sections, maps and footer don't change. Only the sheet is replaced.
- **Updates are manual.** People edit the CSV files, not the HTML. Jeffrey may edit too, so keep the format simple.
- **Personal GitHub account (Andonon), not work.**

## How it works

Plain HTML, CSS and JavaScript in one file. No framework, build step or dependencies.

| File | Role |
|---|---|
| `index.html` | Layout, styles and all the code |
| `events.csv` | Calendar tab. Columns: `start,end,track,location,organizer,type,price,link,notes` |
| `resources.csv` | Training and companies tab. Columns: `section,name,description,price,link` |
| `README.md` | Instructions for whoever edits the CSV files |

`CLAUDE.md`, in `C:\TempDev\XLSR`, holds the working rules for Claude Code. It is outside the repo on purpose.

Behavior to preserve:
- Dates are `YYYY-MM-DD`. `M/D/YYYY` also works, because Excel can rewrite dates. `YYYY-MM` shows as "TBA" at the end of that month.
- Past events are hidden. A **Show past events** checkbox appears once there are any.
- A bad line is skipped, and the page names the file and line number.
- Values from the CSV files are inserted as text, never as HTML. Only `http` and `https` links become links.
- Inside an iframe, the page hides its own title and intro line. It used to show an **Open full page** link too. To restore it, uncomment both the `<a id="open">` element and the `$("open").hidden = false` line in the script. Uncommenting only the script line causes an error that stops the events from loading.
- Every event whose type contains "Race" gets a yellow row, a checkered strip and a **RACE** badge. The badge says **RACE · SPECTATE** if the notes contain "spectator". Past races lose the yellow.
- **Races only** switches the Type filter to `Race` and back.
- Links open in a new tab, so visitors keep XLSR.org open.
- Organizer colors are the `[data-org="..."]` lines at the top of the CSS. Names must match `events.csv` exactly.

## Preview it locally

Opening `index.html` directly shows no events, because browsers block loading the CSV files that way. Run a local server from the repo folder instead:

```
python -m http.server 8000
```

Then open http://localhost:8000. If Python isn't installed, use the VS Code Live Server extension.

Before pushing, check:
- Both tabs load and there are no "Not shown" messages.
- The filters and **Clear filters** work.
- It reads well at phone width (about 390 px).

## Publish

Use Git Bash:

```
cd /c/TempDev/XLSR/xlsr-track-days
git pull
git add index.html events.csv resources.csv README.md HANDOFF.md
git commit -m "Describe the change here"
git push
```

Pushing to `main` is what deploys the page. Allow about 5 minutes. Progress is at https://github.com/Andonon/xlsr-track-days/actions.

The first publish sat in GitHub's queue for a long time while GitHub had an open Actions incident. If a run is stuck, check https://www.githubstatus.com first. Don't push repeatedly, because a new push cancels the run before it.

## Embed it in Google Sites

Troy does this by hand:

1. Edit the Track Days page and click just above the sheet.
2. Go to **Insert > Embed > By URL**, paste the live address and insert it.
3. Drag it to full width and about one screen tall.
4. Check the phone and computer previews, then publish.
5. Remove the sheet and the color legend. Consider keeping the line about XLSR Meetup rides usually going to the races on race weekends.

## Accounts on this computer

This is a work computer, so work and personal accounts are kept apart.

**Git:** this repo has its own `user.name` (Andonon) and a GitHub no-reply `user.email`. Don't change the global Git settings. The remote is `https://Andonon@github.com/Andonon/xlsr-track-days.git`, which tells Git which account to use.

**Claude Code:**
- `C:\TempDev\XLSR\.vscode\settings.json` sets `CLAUDE_CONFIG_DIR` to `C:/Users/CenterTr01/.claude-personal`.
- Open the `XLSR` folder in VS Code, not `xlsr-track-days`, or the setting isn't read.
- In the integrated terminal, `claude` uses the personal account.
- The Claude Code panel ignored this setting and still showed the work account when last checked. Use the terminal for this project unless the panel's **Status** shows the personal account.
- Don't use **Switch account** or **Sign out** in the panel while it shows the work account. That changes the work login everywhere.

## Data notes

Dates were read from the organizers' own sites on December 30, 2026, except MotoAmerica, which came from its published press release.

**Check these:**
- **2-Fast $369, ChampSchool $2,995 and MotoVixens $325** came from the old sheet. No 2027 price was found to confirm them.
- **2-Fast, June at Pacific Raceways:** date still to be announced.
- **MotoVixens and the WMRRA New Racer School:** 2027 dates not posted.
- **OPRT, August 9:** the registration link says `9-9-27`, but the page it opens is titled 8/9/27. That's OPRT's own typo, so leave the link as it is.
- **Track Time:** $339 per day was confirmed for May 30-31 only. The other dates have no price yet.

**Changed from the old sheet, using the providers' current pages:**

| Entry | Old | New |
|---|---|---|
| GoWMST Beginner | $369 | $389 |
| GoWMST Intermediate | $269 | $289 |
| GoWMST Street Skills, now "Advanced Motorcycle Course" | $269 | $389 |
| Yamaha Champions online course | $100 | From $79.95 |
| Track Time multi-day pass | 5 days, $1,395 | 6 days, $1,734 |
| OPRT track day | $309 | $269–$348 |
| California Superbike School | $645–$3,095 | $695–$3,235 |

MotoCorsa was added to the company list because it's in the calendar but wasn't in the sheet.
