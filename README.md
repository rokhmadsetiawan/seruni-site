# Seruni website

The public website of Seruni — an app that helps a family care for one of its members.
Static, no build step; published with GitHub Pages from the `main` branch (root).

- `index.html` — home.
- `privacy.html` — the privacy policy (Indonesian; an English version is published before the
  public release).
- `delete-account.html` — the account deletion request form.
- `assets/style.css` — one `:root` token block.
- `assets/figtree.woff2` — the Figtree face (SIL OFL 1.1).

## Custom domain (owner step)

In Settings → Pages → Custom domain, set `seruni.app` (or `seruni.id`), then point the domain's
DNS to GitHub Pages. Until then the site is served at
`https://rokhmadsetiawan.github.io/seruni-site/`.

## Notes

- The privacy policy is a draft until the owner's review is final. The law was read by the
  agent, not a lawyer; open points are marked inside the document.
- The impact assessment (Pasal 34 + Pasal 31) lives in the product repository, not here.
