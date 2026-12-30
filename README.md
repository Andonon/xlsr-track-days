# XLSR Track Days

The calendar of motorcycle track days, schools and races in Washington and Oregon for [XLSR.org](https://www.xlsr.org). It is a single web page hosted on GitHub Pages and embedded in the XLSR Google Site.

| File | What it does |
|---|---|
| `events.csv` | The event list (**Calendar** tab). Edit this to add or change dates. |
| `resources.csv` | Training and company links (**Training and companies** tab). Edit this to add or change links and prices. |
| `index.html` | The page itself: layout, filters and colors. |

## Add or change an event

1. Open `events.csv` on GitHub and click the pencil icon.
2. Add, edit or delete a line. Leave the first line (the column names) alone.
3. Click **Commit changes**. The live page usually updates within a few minutes, though browsers can show the old list a little longer.

Example:

```csv
2027-05-14,2027-05-15,Pacific Raceways,"Kent, WA",2-Fast,Track day,$295,https://example.com,Novice friendly
```

| Column | Required | Notes |
|---|---|---|
| `start` | Yes | `YYYY-MM-DD`. Use `YYYY-MM` if the day isn't announced yet, and the page shows "TBA". |
| `end` | No | Last day of the event. Leave empty for one-day events. |
| `track` | Yes | Spell it the same way every time, or it appears twice in the filter. |
| `location` | No | Needs quotes because of the comma: `"Kent, WA"` |
| `organizer` | No | Spell it the same way every time. |
| `type` | No | `Track day`, `School` or `Race` |
| `price` | No | Shown exactly as typed, such as `$295`. |
| `link` | No | Must start with `https://` or `http://`. Shown as "Details". |
| `notes` | No | Short text shown next to the location. |

Good to know:

- Every line needs all 8 commas, even when columns are empty.
- Put quotes around any value that contains a comma.
- Lines can be in any order. The page sorts them by date.
- Past events hide themselves. Visitors can tick **Show past events** to see them.

## Add or change a training or company link

Edit `resources.csv` the same way. Entries appear in the same order as the file.

```csv
Track day companies and clubs,OMRRA,Oregon Motorcycle Road Racing Association,,https://www.omrra.com/
```

| Column | Required | Notes |
|---|---|---|
| `section` | Yes | The heading it goes under. A new name makes a new heading. |
| `name` | Yes | Becomes the link. |
| `description` | No | One short line. |
| `price` | No | Shown exactly as typed. |
| `link` | No | Must start with `https://` or `http://`. |

Every line needs all 4 commas, and values containing a comma need quotes.

## Start a new season

1. Add the new year's lines to `events.csv`. Last year's lines can stay, or you can delete them.
2. Check the prices in `resources.csv`, and any name or link that includes a year, such as the Track Time passes.

## Change an organizer's color

Near the top of `index.html`, copy one of these lines and change the name and color. The name must match `events.csv` exactly. Organizers without a line are gray.

```css
[data-org="2-Fast"] { --org: #c2280f; }
```

## Set up hosting

1. In this repository, go to **Settings > Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Choose **main** and **/(root)**, then save.

The page's address is <https://andonon.github.io/xlsr-track-days/>.

To show it on XLSR.org, open the site in Google Sites, open the Track Days page, go to **Insert > Embed > By URL**, paste that address, drag the box to full width and about one screen tall, and publish. You only do this once. Later changes to the CSV files appear without republishing the Google Site.

## Fix a problem

| Problem | What to do |
|---|---|
| "Not shown: line 12 of events.csv" | Check that line's date, track name and commas. The other events still show. |
| "Not shown: line 5 of resources.csv" | Check that line's section, name and commas. |
| "The event list couldn't be loaded" | Check that `events.csv` is in the same folder as `index.html` and is named exactly that. |
| A change isn't showing | Wait a few minutes and refresh. If it still isn't there, look for a failed run in the **Actions** tab. |
| The page is blank when opened from your computer | Expected: no events load that way. Use the GitHub Pages address. |

## Sources

Dates come from the organizers' own schedules. Check them again before each season:

- [2-Fast](https://www.2-fast.org/dates-maps-registration)
- [MotoCorsa](https://motocorsa.com/track-days)
- [OPRT](https://optimum-performance.org/track-days/)
- [Track Time](https://www.tracktime.bike/)
- [California Superbike School](https://superbikeschool.com/schedule/)
- [ChampSchool](https://ridelikeachampion.com/schedule/)
- [WMRRA](https://wmrra.com/race/schedule)
- [OMRRA](https://www.omrra.com/race-schedule/)
- [MotoAmerica](https://www.motoamerica.com/)
- [MotoVixens](https://motovixens.com/) (2027 dates not posted as of December 30, 2026)

Dates and prices can change, so riders should confirm with the organizer before booking.
