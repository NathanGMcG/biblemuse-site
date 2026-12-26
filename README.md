# biblemuse.app

The static website for BibleMuse, the umbrella for Nathan McGregor's two Bible
apps, Selah and Muse. Vercel serves this folder as it is (project
`biblemuse-site`), at the root of biblemuse.app: no build step, no JavaScript, one
shared `style.css`. A push to `main` does **not** update the live site by itself:
redeploy the project in Vercel afterwards.

| Path | Page |
| --- | --- |
| `/` | BibleMuse home, with a card for each app |
| `/selah/` | Selah's home page (the one Google checks for OAuth brand verification) |
| `/selah/privacy/` | Selah's privacy policy |
| `/selah/support/` | Selah's support page |
| `/selah/delete-account/` | Selah's account deletion page |
| `/muse/` | Muse's home page (for Muse's own Google brand check) |
| `/muse/privacy/` | Muse's privacy policy |
| `/muse/support/` | Muse's support page |

`selah/logo.png` and `muse/logo.png` are each app's own icon at 192 px. Muse's is
also the picture given to Google for its sign-in page, so change both together.
Selah's sign-in page shows the full word logo instead, white on black.

`contact@biblemuse.app` is the address on every page. It isn't a mailbox: Forward
Email's free plan sends it on, from two MX records and one encrypted TXT record in
GoDaddy. Where it goes is hidden on purpose, so don't write that address here.

`.vercelignore` keeps this file and the two below off the site. `CNAME` and
`.nojekyll` are only for GitHub Pages, in case the site ever moves there.

## The Selah pages are mirrors

`selah/privacy/`, `selah/support/` and `selah/delete-account/` are copies of
`docs/privacy.html`, `docs/support.html` and `docs/delete-account.html` in the
Selah repo, which (with `PRIVACY.md` for the privacy policy) are the source of
truth. Only the internal links and the stylesheet differ. When one of those
pages changes in the Selah repo, copy the new text here in the same change.

One thing in `selah/privacy/` is ahead of the Selah repo: the "If you sign in
with Google" paragraph (and its mention under "Who else is involved"), added on
24 December 2026 for Google's brand check. Copy it back to `PRIVACY.md` and
`docs/privacy.html` there.

The contact address is ahead too, for both apps: these pages say
`contact@biblemuse.app` since 26 December 2026, and the app repos still have the
old one. Keep the new one here when you copy a page across.

## So are Muse's policy and support pages

`muse/privacy/` and `muse/support/` are copies of `docs/privacy.html` and
`docs/support.html` in the Bible Study repo, on the same terms. The privacy
address is built into the app and both are given to Apple, so neither can move.
