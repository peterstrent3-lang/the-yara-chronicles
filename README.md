# Yara of Kijani — GitHub Pages site

Public website for **Yara of Kijani**, Book 1: *Daughter of Two Worlds*,
written by BiomassFlood, with AI assistance from Luna for drafting and editing.

This is a plain static site — one `index.html` plus files under `assets/`.
No build step, no server, no database. It works on GitHub Pages as-is.

## What's in here

- `index.html` — the whole site: book trailer, story overview, characters,
  Vey'kar species, Kijani, outline, disclaimer, and the prologue + Chapters 1–20
  in full text with audiobook players (20 of 20 chapters, 682 min 26 sec total).
- `assets/` — chapter MP3s (prologue 6:44, Ch1 23:52, Ch2 17:51, Ch3 22:52, Ch4 29:27, Ch5 32:37, Ch6 35:41, Ch7 34:25, Ch8 33:59, Ch9 34:31, Ch10 34:30, Ch11 35:25, Ch12 34:29, Ch13 38:39, Ch14 38:34, Ch15 37:56, Ch16 38:18, Ch17 38:55, Ch18 37:35, Ch19 37:06, Ch20 38:59), story-overview + 6 trailer
  narration clips, hero + 4 trailer images, and the site artwork.
- `icon.webp` — site icon (not currently referenced by the page).
- `.nojekyll` — tells GitHub Pages to serve the files exactly as they are.

Features: click-to-listen read-along (tap any story paragraph and the audio
jumps to that part — 1,656 mapped paragraphs), native audio players, autoplay
toggle (off by default), pause-when-you-leave, and a Now Playing bar.

## How to deploy (GitHub Pages)

1. **Create a GitHub account** at https://github.com/signup (free),
   if you don't have one yet.
2. **Create a new repository** (the `+` menu → New repository):
   - Name: `the-yara-chronicles`
   - Public
   - Leave "Add a README file" **unchecked** (this folder already has one).
3. **Upload these files** to the repository:
   - On the new repo page, click **"uploading an existing file"**.
   - Drag in everything in this folder: `index.html`, `README.md`,
     `.nojekyll`, `icon.webp`, and the whole `assets` folder.
     (If your browser won't upload the `.nojekyll` file because it's hidden,
     create it on GitHub instead: Add file → Create new file → name it
     `.nojekyll` → leave it empty → Commit.)
   - Click **Commit changes**.
4. **Turn on Pages:** repo **Settings → Pages** (left sidebar) →
   under "Build and deployment", Source: **Deploy from a branch**,
   Branch: **main**, Folder: **/(root)** → Save.
5. **Wait a minute or two.** GitHub will show your live address at the top
   of the Pages settings, like:
   `https://<your-username>.github.io/the-yara-chronicles/`
   Open it in Chrome on your phone — it's a normal website, no Muse app needed.

## Updating the site later

When a new chapter is written (Book 1 is complete — all 20 chapters are written), replace `index.html` and
add the new chapter's MP3 to `assets/` in the repo (same upload flow), and
the live site updates automatically. The URL stays the same — no new links.

## Notes

- The site previously lived on Muse-only links, which only opened inside the
  Muse app and whose audio seeking did not work on the user's phone. This
  GitHub Pages version is a real website that opens in any browser.
- Chapter 2's closing scene was recorded and appended in Fix Pass 1
  (2026-12-25); its last two paragraphs are now mapped for click-to-listen.
  The recap lines at the top of Chapters 2–6 are headers only and are
  intentionally not read aloud.
- All story text, characters, and worldbuilding are the author's original
  work. See the disclaimer section on the site.
