# Shoe Rotation

A small web app for the iPhone (works in any browser) that suggests which running shoe to wear next and keeps your shoes in an even rotation, by **number of runs, not kilometres**.

No account, no server, no Strava connection: everything is stored on the phone. Shoes and past runs can optionally be imported from a Strava data export.

**App:** https://jhammer92.github.io/shoe-rotation/
Open it in Safari → Share → **Add to Home Screen**. It then opens full-screen like an app, and iOS keeps its data.

## Using it

1. **Shoes tab → + Add shoe.** For each shoe set:
   * **Surface:** Tarmac, Trail, or both (for shoes you use on both), or mark it as a **non-running shoe** (never suggested)
   * **Good for:** All purpose, Long run, Tempo / Intervals, Race (one or more; none = all purpose)
   * **Include in rotation balance:** turn off for shoes you want to keep fresh (e.g. race shoes)
   * **Retired:** keeps the history, never suggested
   * optionally the kilometres the shoe already had before you started logging
2. **Suggest tab:** choose the surface (**Tarmac / Trail / Mixed**) and the run type (**Easy / Long / Tempo / Race**). The app shows the shoe to wear and alternatives, with reasons.
3. **After the run**, tap **“Log this run with …”** (or **+ Log run** at the top) to record the shoe, date, surface, type and optionally the distance. Runs can be edited or deleted in the **Runs** tab.
4. **Settings → Save backup file** now and then (e.g. to iCloud Drive). A backup can be restored from a file or pasted text.

## Importing from Strava (optional, e.g. on first setup)

Strava's API now needs a paid subscription, but your **data export** is free:

1. On strava.com in Safari (not the Strava app): Settings → My Account → **Download or Delete Your Account** → **Request your archive**.
2. Strava emails a download link (can take a few hours). Download the ZIP on the iPhone.
3. In the app: **Settings → Import from Strava → Choose Strava export** (or **Import … from a Strava export** on the first screen) and pick the ZIP. If iOS unzipped it, pick `activities.csv` and `shoes.csv` together.
4. Review the shoes found. For each one you see its runs, how many were trail runs and when it was last used. The surface is guessed from the share of trail runs (≥ 75 % → trail, 25–75 % → tarmac & trail). Shoes only used for walks or hikes become non-running shoes. Shoes unused for 6 months are pre-marked as retired. Choose how far back runs are imported; older runs still count towards each shoe's kilometres.

**Shoes shown as numbers:** some exports (e.g. German ones) only give Strava's internal shoe number for each activity, and `shoes.csv` has no numbers, so there is no automatic link between the two. The review then asks “Which shoe is this?” for each number: pick it from your `shoes.csv` list or type a name. “Look it up on Strava” opens that shoe's page on strava.com. A number used only for trail runs or only for hikes is pre-filled when exactly one shoe has that default sport type in Strava. The app remembers the numbers, so later imports recognise your shoes automatically.

Runs ≥ 18 km are imported as long runs, all others as easy runs (you can edit them). Importing a newer export later skips runs that are already in the app, and shoes already in the app keep their settings. The export itself is read on the phone and never uploaded.

## How the suggestion works

**Suitability** (0–1) = purpose fit × surface fit.

| planned ↓ / shoe purpose → | All purpose | Long run | Tempo | Race |
|---|---|---|---|---|
| Easy  | 1.0 | 0.8 | 0.3 | 0 |
| Long  | 0.7 | 1.0 | 0.3 | 0.15 |
| Tempo | 0.5 | 0.2 | 1.0 | 0.6 |
| Race  | 0.3 | 0.1 | 0.6 | 1.0 |

| planned surface ↓ / shoe → | Tarmac | Trail | Tarmac & trail |
|---|---|---|---|
| Tarmac | 1.0 | 0.35 | 0.9 |
| Trail  | 0.25 | 1.0 | 0.9 |
| Mixed  | 0.4 | 0.9 | 1.0 |

Shoes are grouped by fit: **ideal** (≥ 0.85), **good** (≥ 0.5) or **poor**. The best group always wins. Within a group:

`score = suitability + strictness · balance + restBonus · rest`

* **balance:** every logged run counts 0.5^(age / half-life) (default half-life 14 days), so this measures how many runs a shoe had recently, independent of distance. balance = (average of the rotation shoes suitable for that terrain − this shoe) / average, limited to [−1.5, 1]. Shoes excluded from the rotation get 0.
* **rest:** days since the shoe was last used, divided by 4 and capped at 1.

Strictness (0.6), rest bonus (0.25), half-life and the “recent” window can be changed in Settings. The tables are `FIT` and `SURF_FIT` in `index.html`.

## Files
`index.html` (the whole app), `manifest.webmanifest`, `icon-180.png`, `icon-512.png`.
