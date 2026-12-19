# Graduation card

A single-page card: everything lives in `index.html`.

## Put it on GitHub Pages

1. Create a new repository on GitHub (pick a name that's hard to guess).
2. Upload `index.html` (and the `photos` folder, if you add one).
3. In the repo, go to **Settings → Pages**. Under "Build and deployment", pick **Deploy from a branch**, then branch `main` and folder `/ (root)`. Save.
4. After a minute or two the link shows up at the top of that page: `https://<your-username>.github.io/<repo-name>/`.

Heads-up on privacy: on a free GitHub account, a Pages site is public to anyone who has the link, even when the repo is private. The page has a `noindex` tag so search engines skip it, so an obscure repo name is your real protection.

## Adding photos (optional)

Make a folder called `photos` next to `index.html` and add JPGs named
`memory-1.jpg` through `memory-10.jpg`. Each one shows up at the top of the matching memory card. Any you leave out are skipped.
iPhone photos are often HEIC, so export or convert them to JPG first and keep them under ~1–2 MB each.
