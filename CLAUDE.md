# CLAUDE.md

The website of Mavloc, https://mavloc.bang-labs.eu: one page that explains what the app does. Plain HTML and CSS, no build step, no scripts.
Cloudflare Workers serves this repo's files from `main` as they are (`wrangler.jsonc`; the project there is `mavloc`), so a push is live within a
few minutes. A file that isn't part of the site goes in `.assetsignore`. **The repo is public.**

- **The look is that of bang-labs.eu/snippets/ and /tasks/** (owner, 2026-12-30). `site.css` begins with a copy of what those pages use from
  the `website` repo; change them together.
- **Write "Mavloc", never in capitals** except the drawn logo (owner, 2026-12-31): Siri and screen readers spell capitals out.
- **Say only what the app does today.** The app is `../ios.mavloc-cs`. When a storage service or the App Store becomes real, change the page's
  words: "Cloud accounts" and the two "internal testing" lines. CarPlay is left out until it is in the App Store version (owner, 2026-12-30).
- **`privacy.html` has the words of `PrivacyView` in the app**, and the front page's privacy section sums them up. Change all three together.
- **`support.html` and `privacy.html` are the App Store's support and privacy addresses** (`/support`, `/privacy`): never move them.
- **The pictures** in `shots/` are the real app on a simulator, playing CC0 music from `../libtune/demo` with covers drawn by its `get-music`.
  Never photograph a real library: its covers belong to others. 630 × 1368 JPEG. `og.png` (1200 × 630) is the link preview.
- **People write to apple@bkjems.eu** (owner, 2027-01-02), as for GlyphClock. No download button until Mavloc is in the App Store.
