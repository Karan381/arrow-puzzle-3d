# Host this site on GitHub Pages (free, about 5 minutes)

Upload everything in this folder **except this HOW-TO-HOST.md**: `index.html`, `privacy-policy.html`, `style.css`, `icon.png`, `banner.png`, `.nojekyll`.

1. Sign in at https://github.com (create a free account if needed).
2. Top-right **+** → **New repository**
   - Repository name: **`arrow-puzzle-3d`** (use exactly this so the link matches the game)
   - Visibility: **Public** (Pages is free only for public repos)
   - Click **Create repository**
3. On the new repo page click **uploading an existing file**, then drag in the files above and click **Commit changes**.
   - `.nojekyll` is hidden in Windows Explorer. It's optional, so it's fine to skip it.
4. Repo **Settings** → **Pages** (left menu)
   - Source: **Deploy from a branch**
   - Branch: **main**, folder **/ (root)** → **Save**
5. Wait 1–2 minutes and refresh. GitHub shows: *Your site is live at*
   `https://karan381.github.io/arrow-puzzle-3d/`

Your privacy policy URL (paste this into Play Console → App content → Privacy policy):

```
https://karan381.github.io/arrow-puzzle-3d/privacy-policy
```

Open that link on your phone to check it works **before** pasting it into Play Console.

## Important
- The game's Settings → Privacy Policy button opens
  `https://karan381.github.io/arrow-puzzle-3d/privacy-policy`, so the repo **must** be named `arrow-puzzle-3d` under the account Karan381.
- The "Get it on Google Play" button on the home page works only after the game is published.
- If you change anything in the game's data use (for example, adding analytics, login or in-app purchases), the policy must be updated too.
- For Play Console, paste the YouTube link of your trailer into Store listing → Video (Play does not accept mp4 uploads).
