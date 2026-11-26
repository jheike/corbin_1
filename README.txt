corbin.de redesign concept - static website
===========================================

Open index.html in a browser to view the German home page. English pages are in the en folder (en/index.html is the English home page); German subpages are in the de folder.

Structure
  index.html            German home page
  impressum.html        Imprint (data copied from the current site; needs review)
  datenschutz.html      Privacy policy PLACEHOLDER (must be rewritten and legally reviewed)
  de/                   German subpages: Modelle, Individualisierung, Konfigurator, Angebot, Bestellung, Kontakt, Harley-Davidson
  en/                   English pages: index, Brands, Custom, Configurator, Quote, Order, Contact, Harley-Davidson

Before going live
  1. Replace every [BRACKETED] placeholder (photos, prices, surcharges, shop terms).
  2. Rewrite datenschutz.html and have the legal pages reviewed.
  3. The quote and configurator forms open the visitor's email program with a prepared message (mailto). To receive requests without that step, connect them to a form service or server-side email handling.
  4. Fonts: the pages name Inter and Space Grotesk but do not load them from Google, to avoid third-party requests. Add self-hosted font files if you want that exact look; otherwise system fonts are used.
  5. Serve the site over HTTPS.
