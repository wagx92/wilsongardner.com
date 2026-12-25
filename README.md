# wilsongardner.com

One static page. Everything that gets hosted is in `site/`. There is no build step.

**Preview:** open `site/index.html` in a browser, or run
`python3 -m http.server 8000 --directory site` and visit http://localhost:8000.

**Font:** Inter, served from `site/inter.woff2` (license in `site/inter-license.txt`).

**Before going live:** email runs on this domain. Leave the nameservers and the
MX, SPF, DKIM and DMARC records alone; hosting the page should only need the web
records (A/AAAA/CNAME) changed.

Set up the hello@wilsongardner.com alias and send it a test message first; the
page links to it.
