# Falaj Foundation (archival copy)

Static archival copy of the Falaj Foundation charity website, extracted from the Framer-published reference site for preservation and review.

- Source URL: https://fearless-championship-917407.framer.app/
- Canonical domain in the original HTML: https://falaj-charity.framer.website/
- Live copy: https://abizglobalservices.github.io/falaj-foundation/?v=1
- Pages: 21 (Home, Causes, Donate, Impact, Stories, Volunteer, Contact, 8 cause detail pages, 6 story detail pages)

## Legal note

This is an archival copy of a Framer-published site. All branding, text, images and other content belong to their respective owners (Falaj Foundation and/or the original site creators). This copy is kept for archival and review purposes; do not present the content as your own. See LICENSES.md for third-party components.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/ . To simulate the GitHub Pages sub-path, serve the parent folder and open http://localhost:8000/falaj-foundation/ .

## Notes

- Analytics/trackers from the reference (Framer events) were removed.
- The Framer editor bar (platform chrome for site editors, loaded from framer.com) is replaced by a local no-op stub (`assets/js/editorbar-stub.mjs`) so the copy makes no editor-service requests.
- Framer CMS data files are served locally. The CMS client normally fetches byte ranges via a `?range=` query that only Framer's CDN honours; two CMS chunks were patched minimally to slice the full local file instead, with identical results.
- The Framer router base path (`siteCanonicalURL`) points at this GitHub Pages URL so client-side navigation works under the `/falaj-foundation/` sub-path. If you move the site to another domain or path, update that value in `assets/js/script_main.d0xQf815.mjs` and the canonical/og URLs in the HTML.
- Forms are visually preserved but real submission is disabled locally (nothing is sent or stored); connect them to a form backend before real use. The Donate page's GiveFlow component has no live Stripe link configured, matching the reference; add a Stripe payment link in the GiveFlow settings/code to take payments.
- Backend features (donations processing, accounts, search indexing) do not run on static hosting.
