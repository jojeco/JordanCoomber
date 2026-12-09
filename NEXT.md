# Next Micro-Improvement Ideas

A few small, scoped follow-ups noticed while fixing the mobile nav in this pass:

- **Meta tags / SEO**: `index.html` has no `<meta name="description">`, Open Graph tags,
  or a `<meta name="theme-color">`. It's a public profile/portfolio page, so a short
  description + OG image would help link previews (LinkedIn, Discord, etc.) and search
  indexing.
- **Empty/placeholder content in Accolades section**: `index.html` around the
  `#accolades` section has two empty `<p></p>` tags (lines ~181-182) left over from
  removed content. Low-risk cleanup, but content-adjacent so flagging rather than
  touching it in this pass.
- **Broken GitHub footer link**: the footer GitHub icon links to `https://github.com/`
  (no username) instead of Jordan's actual GitHub profile — a genuine broken link, not
  just a nice-to-have.
- **Image alt text / accessibility pass**: a few `<img>` and icon-only elements (e.g.
  the team photo, `<i>` icon links in the footer) could use more descriptive `alt`
  text or `aria-label`s for screen readers — the footer's icon-only links
  (GitHub/email/LinkedIn) currently have no accessible name at all.
