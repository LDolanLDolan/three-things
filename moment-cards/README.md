# Moment Cards

Six small invitations, one for each sense. Nothing to remember, nothing to get right.
Part of *Audio Without Apparatus* (Lita Doolan, King's College London, 7 January 2027).

- **On your phone:** flip through the cards one at a time (swipe or tap Next).
- **On the big screen:** add `#screen` to the end of the address. All six cards show at once (tap one for full screen), with a word wall and a QR code that points people to the phone view.

The page is one self-contained file (`index.html`). It needs no sign-in, and the QR code works even without internet.

## Put it on your GitHub Pages

### Option A: add it to your existing GitHub Pages site (easiest)

1. Go to github.com and open the repository that already runs your Pages site (the one with Christine's timeline).
2. Click **Add file** → **Upload files**.
3. Drag in the whole `moment-cards` folder (so the file ends up at `moment-cards/index.html`).
4. At the bottom, click **Commit changes**.
5. Wait a minute or two, then open: `https://ldolanldolan.github.io/<your-repo-name>/moment-cards/`
   (If your site lives in a repo called `ldolanldolan.github.io`, it's simply `https://ldolanldolan.github.io/moment-cards/`.)

### Option B: give it its own repository

1. On github.com, click **+** (top right) → **New repository**.
2. Name it `moment-cards`, set it to **Public**, and click **Create repository**.
3. Click **uploading an existing file**, drag in `index.html` (and this README if you like), then **Commit changes**.
4. Go to **Settings** → **Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
5. After a minute or two, your page is at: `https://ldolanldolan.github.io/moment-cards/`

## Before the talk

- Open the address on your phone and on a laptop to check both views.
- For the slide, use the big-screen address (ending `#screen`) on the presenting computer. The QR code on it sends the audience to the phone view.
- Words you add to the wall are kept on that one screen only (they survive a refresh, but nobody else sees them). Use **Clear wall** before you start.
- Fonts load from Google Fonts; if the venue has no internet the page still works, with a similar standard font.

## Credits

QR codes are made with *qrcode-generator* by Kazuhiko Arase (MIT licence), built into the page.
