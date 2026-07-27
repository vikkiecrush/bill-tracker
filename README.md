# Bill Tracker

A standalone bill tracker — debit/credit bills, a debt payoff planner, and savings goals.
Data is stored only in your phone's browser (localStorage) — nothing is sent anywhere.

## Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `bill-tracker`).
2. Upload all 6 files in this folder (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`) to the repo — they're all flat, no folders to worry about.
3. In the repo, go to **Settings → Pages**.
4. Under "Build and deployment", set **Source** to "Deploy from a branch", pick the `main` branch and `/ (root)` folder, then **Save**.
5. Wait a minute or two, then GitHub will give you a URL like:
   `https://<your-username>.github.io/bill-tracker/`

## Add to your phone's home screen

**iPhone (Safari):**
1. Open the GitHub Pages URL in Safari (must be Safari, not Chrome).
2. Tap the Share icon → **Add to Home Screen** → Add.

**Android (Chrome):**
1. Open the URL in Chrome.
2. Tap the ⋮ menu → **Add to Home screen** (or you may see an automatic "Install app" prompt).

Once added, it opens full-screen like a normal app, with its own icon.

## Notes

- Your bills and savings goals are saved in the browser on that specific device. They won't sync across devices or if you clear browser data.
- The debt payoff comparisons and any figures shown are estimates, not financial advice.
