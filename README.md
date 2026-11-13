# I’m Bored website

Live site: https://ultim8digital.github.io/im-bored/

This repository owns the standalone I’m Bored marketing website, its 50 locale pages, privacy policy, support, and all images, fonts, and store badges used by the site.

## Publishing

GitHub Pages publishes the root of `main`. The website is static; `.nojekyll` is intentional. No build step or service credentials are required.

- `index.html`: default English page.
- `<locale>/index.html`: 49 additional locale pages.
- `privacy.html` and `support.html`: 50-language legal/help pages; a locale hash such as `#ru`, `#hi`, or `#ur` selects the language.
- `landing.css`, `landing.js`, and `assets/`: self-contained shared presentation assets.
- `sitemap.xml`: 50 canonical product-page URLs.
- `support-legacy-0.2.html`: retained support for the earlier app version.
- The existing `google*.html` file must remain in place to preserve Google site verification.

## Previous website

The former URLs under `https://ultim8digital.github.io/periodic-table/mne-skuchno/` are compatibility addresses. They redirect to matching pages here and preserve query strings and locale fragments in browsers with JavaScript. The former host is GitHub Pages, so those compatibility pages use immediate HTML redirects plus JavaScript, not HTTP 301/308 responses.

Publish future I’m Bored website changes in this repository. Do not restore the former full website in the Periodic Table repository. Keep old compatibility URLs working for existing app and storefront links.
