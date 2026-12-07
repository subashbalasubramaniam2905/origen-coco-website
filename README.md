# Origen Coco website

The live Origen Coco website (coconut and coir products, Pollachi, Tamil Nadu), built as static HTML
from the Flagship template. Everything that is published is in `site/`:

- `site/index.html`: the homepage (Flagship).
- `site/assets/`: photos and logos.
- `site/brochures/`: the brochure gallery, browsable brochures and PDFs (see `site/brochures/README.md`).
- `site/signature/`: the email signature page. Email apps load the HD logo
  (`site/signature/origen-coco-signature-logo-hd.png`) from this site, so keep that file at the same address.

## Hosting

Hosted on Cloudflare Pages, connected to this repository's `main` branch:

- Framework preset: None
- Build command: (leave empty)
- Build output directory: `site`

Every push to `main` deploys; other branches get preview links.

The other eleven homepage templates and their gallery were removed when Flagship was chosen
(December 2026). They are still in the git history.

`shanmuga-cocos/` is a separate project kept in the same repo: ten homepage templates and a working
prototype for Shanmuga Cocos (coconut procurement). It is outside `site/`, so it is not published
on the Origen Coco website. See `shanmuga-cocos/README.md`.

Before launch: connect the enquiry form to a form service, add the factory's exact map location and
the social media account links.
