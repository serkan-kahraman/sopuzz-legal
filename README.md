# sopuzz-legal

Public legal & support pages for the **SoPuzz** mobile game (Luxpuzz Games),
hosted on GitHub Pages. Kept in a separate public repo so the main app repo can
stay private.

## Pages
- `index.html` — support / landing (links + contact)
- `privacy-policy.html` — Privacy Policy (EN/TR/FR/DE, language switcher)
- `terms.html` — Terms of Service (EN/TR/FR/DE)

All pages are static, self-contained (no build, no dependencies) and pick the
language from `?lang=xx` or the browser, defaulting to English.

## Deploy (GitHub Pages)

```bash
# 1) create a PUBLIC repo and push (run inside this folder)
git init
git add .
git commit -m "SoPuzz legal & support pages"
git branch -M main
gh repo create serkan-kahraman/sopuzz-legal --public --source=. --remote=origin --push
#   (or: create the repo on github.com, then: git remote add origin <url> && git push -u origin main)

# 2) enable Pages: repo → Settings → Pages → Source: "Deploy from a branch",
#    Branch: main / (root) → Save.
```

Resulting URLs:
- Privacy: `https://serkan-kahraman.github.io/sopuzz-legal/privacy-policy.html`
- Terms:   `https://serkan-kahraman.github.io/sopuzz-legal/terms.html`
- Home:    `https://serkan-kahraman.github.io/sopuzz-legal/`

Use the Privacy URL in Play Console → App content → Privacy policy, and the Home
URL as the store listing website. Contact email: `akalydev@gmail.com`.
