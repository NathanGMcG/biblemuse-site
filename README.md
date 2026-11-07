# biblemuse.app

The static website for BibleMuse, the umbrella for Nathan McGregor's two Bible
apps, Selah and Muse. GitHub Pages serves this folder as it is, at the root of
biblemuse.app: no build step, no JavaScript, one shared `style.css`.

| Path | Page |
| --- | --- |
| `/` | BibleMuse home, with a card for each app |
| `/selah/` | Selah's home page (the one Google checks for OAuth brand verification) |
| `/selah/privacy/` | Selah's privacy policy |
| `/selah/support/` | Selah's support page |
| `/selah/delete-account/` | Selah's account deletion page |
| `/muse/` | Muse's page |

`CNAME` tells GitHub Pages the custom domain; `.nojekyll` tells it to serve the
files as they are rather than run them through Jekyll.

## The Selah pages are mirrors

`selah/privacy/`, `selah/support/` and `selah/delete-account/` are copies of
`docs/privacy.html`, `docs/support.html` and `docs/delete-account.html` in the
Selah repo, which (with `PRIVACY.md` for the privacy policy) are the source of
truth. Only the internal links and the stylesheet differ. When one of those
pages changes in the Selah repo, copy the new text here in the same change.
