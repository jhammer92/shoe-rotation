# Shoe Rotation

A small web app for the iPhone (works in any browser) that suggests which running shoe to wear next and keeps your shoes in an even rotation, by **number of runs, not kilometres**.

No account, no server, no Strava: everything is stored on the phone.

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
