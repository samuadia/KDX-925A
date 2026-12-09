# KDX 925A – Daily Payments Journal

A calendar-based payments journal that runs on GitHub Pages. No server and no build step.

- **You (owner):** add, edit and delete payments, then save them to GitHub.
- **Other person:** opens the normal link and can only view.

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `data.json` | The saved payments (everyone sees this) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | The app icon and name used when you add it to your home screen |

## 1. Put it on GitHub
1. On github.com, click **New repository**. Name it `kdx-925a` (GitHub does not allow spaces in names). Choose **Public**.
2. Click **uploading an existing file** and upload `index.html`, `data.json` and `.nojekyll`. Commit.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, pick **main** and **/ (root)**, then **Save**.
4. After about a minute your journal is live at `https://YOUR-USERNAME.github.io/kdx-925a/`

## 2. Share it (view only)
Send the normal link above. Anyone who opens it sees the calendar and entries with no add or edit forms.

## 3. Edit it yourself
1. Open `https://YOUR-USERNAME.github.io/kdx-925a/#edit` on your phone or computer. It stays in edit mode on that device.
2. Add or change payments. They are stored on your device first (a dot appears on **Save to GitHub**).
3. Tap **Save to GitHub** so everyone else sees the update (about a minute).

### One-time token for "Save to GitHub"
1. GitHub → your profile picture → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. **Repository access:** *Only select repositories* → `kdx-925a`.
3. **Permissions → Repository permissions → Contents:** *Read and write*.
4. Generate it, copy it, and paste it when the page asks. It is kept only in this browser. Clearing your browser data removes it, and the page asks again if GitHub rejects it.

No token? Tap **Download data.json**, then on GitHub open `data.json`, click the pencil/upload option and replace it with the downloaded file.

## Important notes
- **Privacy:** GitHub Pages on a free account needs a **public** repository, so `data.json` and the page are readable by anyone who finds the link or repo. Don't put anything sensitive in it. A private repo with Pages needs a paid GitHub plan.
- **View only is by design, not a lock.** Other people can open `#edit` too, but their changes stay on their own device and never reach everyone else. Only someone with write access to your repository (or your token) can change what viewers see.
- Keep your token private. If it leaks, delete it in GitHub's token settings and make a new one.
- To test on your computer, run `python3 -m http.server` in this folder and open `http://localhost:8000/#edit`. Opening `index.html` directly from disk can't load `data.json`.
