# esports.streamerosai.com (redirect)

Redirect stub for `esports.streamerosai.com`. Esports Hub now lives at https://esport.streamerosai.com

GitHub Pages cannot send a 301, so every old page is a small page that redirects in the browser (meta refresh and
script), names its new address as canonical, and keeps the path, query string and hash. `404.html` catches any URL
without its own page. A visit that came from another site gets `utm_source` set to that site, so the new site's
analytics still see where it came from.

Built by a script from the site's own page list; rebuild it only if the old URLs need new targets.
