# wilsongardner.com

One static page. Everything that gets hosted is in `docs/`. There is no build step.

**Preview:** open `docs/index.html` in a browser, or run
`python3 -m http.server 8000 --directory docs` and visit http://localhost:8000.

**Font:** Inter, served from `docs/inter.woff2` (license in `docs/inter-license.txt`).

**Hosting:** GitHub Pages, publishing the `docs/` folder. Pushing a change to the
published branch updates the live site.

**DNS:** email runs on this domain. Leave the nameservers and the MX, SPF, DKIM
and DMARC records alone; hosting the page only needs the web records
(A, AAAA and the `www` CNAME) changed.
