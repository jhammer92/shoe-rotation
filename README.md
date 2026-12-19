# Shoe Rotation – web app

One page (`index.html`) plus a manifest and icons. No server and no build step. It talks directly to Strava from your phone's browser.

## 1. Put it online with GitHub Pages (free, ~5 min)

1. Sign in at <https://github.com> (or create a free account).
2. Top right **+** → **New repository** → name: `shoe-rotation`, **Public** → **Create repository**.
3. On the new repository page click **uploading an existing file**, drag in all four files
   (`index.html`, `manifest.webmanifest`, `icon-180.png`, `icon-512.png`) → **Commit changes**.
4. Repository **Settings** → **Pages** → *Source*: **Deploy from a branch**, Branch: **main**, folder **/(root)** → **Save**.
5. After about a minute the app is live at
   `https://<your-github-username>.github.io/shoe-rotation/`

The repository only contains the app's code. Your Strava Client Secret and data are never uploaded: they stay in your phone's browser.

## 2. Create the Strava API application

<https://www.strava.com/settings/api>

* **Website:** `https://<your-github-username>.github.io/shoe-rotation/`
* **Authorization Callback Domain:** `<your-github-username>.github.io`
* Note the **Client ID** and **Client Secret**.

(If you already created one for the Xcode version, just edit these two fields.)

## 3. Install on the iPhone

1. Open the app's address in **Safari**.
2. **Share** button → **Add to Home Screen** → Add. Chrome on iOS can do the same via its share menu, but Safari is the more reliable choice.
3. Open **Shoe Rotation** from the home screen → **Settings** tab → enter Client ID + Secret → **Save & connect with Strava** → log in and keep **all permission boxes ticked**.
4. If the login ends in a Safari window showing **“Almost done”** instead of returning to the app, tap **Copy**, switch back to the home-screen app, paste the text into **“Paste login code”** and tap **Use pasted code**. This is only needed once; afterwards the app stays connected.
5. **Shoes** tab: give every shoe a profile (Tarmac / Trail / Non-running, plus purposes).

Updates: replace `index.html` in the repository. The app picks up the new version the next time it loads.

## Notes

* **Retired shoes:** on every sync the app asks Strava about each shoe it knows (`GET /gear/{id}`), including shoes only seen on older activities. Retired or deleted shoes move to “Retired on Strava”, are never suggested and don't count for balance. After a sync you see which ones were newly retired or un-retired.
* **Backups:** shoe profiles live in the browser. iOS keeps data for home-screen apps, but use *Settings → Copy backup* once in a while and keep the text in Notes.
* **Recommendation:** shoes whose purpose and surface fit the run well (suitability ≥ 0.5) always rank first. Among them,
  `score = suitability + strictness·balance + restBonus·rest`, where balance compares exponentially weighted **run counts** (half-life 14 days), not kilometres. Details and sliders are in Settings.
