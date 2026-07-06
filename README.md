# The File — install as an app on your phone

This isn't a Play Store app (that needs a full Android build toolchain and a
developer account), but this gets you the same result: an icon on your home
screen, full-screen, works offline, and remembers your progress and streaks
day to day.

## Fastest path — GitHub Pages (free, ~10 minutes, no coding)

1. Go to **github.com** and make a free account if you don't have one.
2. Click the **+** in the top right → **New repository**.
   - Name it anything, e.g. `thefile-app`.
   - Set it to **Public**.
   - Click **Create repository**.
3. On the new repo page, click **uploading an existing file** (or drag files
   in). Upload all 5 files from this folder:
   - `index.html`
   - `manifest.json`
   - `service-worker.js`
   - `icon-192.png`
   - `icon-512.png`
4. Click **Commit changes**.
5. Go to **Settings → Pages** (left sidebar).
6. Under "Build and deployment", set **Source: Deploy from a branch**,
   branch: `main`, folder: `/ (root)`. Click **Save**.
7. Wait about a minute, then refresh — GitHub shows you a live URL like:
   `https://yourusername.github.io/thefile-app/`
8. Open that link on your **phone**, in **Chrome**.
9. Tap the **⋮** menu → **Add to Home screen** (or you'll see an automatic
   "Install app" banner). Confirm.

You now have an app icon on your home screen. Opening it launches full-screen,
no browser bar, and it'll keep working even with no signal once you've opened
it at least once while online.

## Simpler, no-hosting option (fewer features)

If you just want it *now* without the steps above: open `index.html` directly
in Chrome on your phone, then **⋮ → Add to Home screen**. You get the icon and
full-screen window immediately. The only thing you lose without proper
hosting is the offline service worker cache — but your checkbox progress,
streaks, and history still save fine, since that part uses your phone's local
storage, not the internet.

## What's saved automatically

- Today's checked tasks
- Your day-by-day history (last 60 days)
- Current streak + best streak (a "streak day" = every single box closed)

Tap **Reset all saved data** on the Stats tab if you ever want to start clean.
