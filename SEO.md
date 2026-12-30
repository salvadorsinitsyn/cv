# Search engines: instructions

This file is public, like everything in this repository. Checked on 29 December 2026.

## 1. The address

The address is `https://salvadorsinitsyn.at/`, an own domain. Domain, DNS and email are described in `DOMAIN.md`. Finish that setup before registering here.

GitHub redirects the old github.io address of this repository to the domain. Never register or share the github.io address.

## 2. Before registering

- [ ] All placeholders are replaced, and every page, `sitemap.xml` and `robots.txt` shows the final address.
- [ ] The dummy recordings are replaced or removed.
- [ ] `https://salvadorsinitsyn.at/robots.txt` opens, and its `Sitemap:` line shows the final address.
- [ ] `https://salvadorsinitsyn.at/sitemap.xml` opens and shows the final address.
- [ ] The pages pass https://search.google.com/test/rich-results and https://validator.schema.org.

## 3. Register

Use your own accounts. Verification files must stay in the repository for good: deleting one ends the verification.

### Google (essential)

1. Open https://search.google.com/search-console and sign in with your Google account.
2. Add the site: choose **Domain**, enter `salvadorsinitsyn.at`, and add the TXT entry shown in the Infomaniak DNS zone. Keep it for good.
3. **Sitemaps** → enter the full sitemap address → **Submit**.
4. Paste the address of each language page into the search bar at the top → **Request indexing**. Three pages: `/`, `/en.html`, `/ru.html`.

### Bing (essential; DuckDuckGo takes most of its results from Bing)

1. Finish Google first. Open https://www.bing.com/webmasters and sign in.
2. Choose **Import from Google Search Console**, allow access, select the site, **Import**. This takes over verification and sitemap.
3. Check under **Sitemaps** that `sitemap.xml` is listed. If not, submit it.

DuckDuckGo needs no separate registration.

### Seznam (useful: Czech search engine, you worked in Czechia)

1. Open https://search.seznam.cz/wt/pridej-stranku and submit the main address, then `/en.html`.
2. Optional: https://reporter.seznam.cz/wm offers statistics after verification with a file or meta tag. The exact steps there were not checked.

### Yandex (optional: only if you want to be found by Russian-speaking users there)

1. Open https://webmaster.yandex.com/sites/add/, sign in, add the address.
2. Choose the **HTML file** method, upload the file to the repository, then confirm. It can take up to 24 hours.
3. **Indexing → Sitemap files** → add the sitemap address.
4. **Reindex pages** → submit `/ru.html`.

## 4. Afterwards

- After 1–2 weeks, search for `site:salvadorsinitsyn.at` and for your name in Latin and Cyrillic letters.
- In Search Console, check **Pages** (three indexed; `impressum.html` and `datenschutz.html` are excluded on purpose) and **Sitemaps** (no errors).
- Get links. This will help more than any further change to the pages: your YouTube and Instagram profiles, Stadttheater Bad Hall, both choirs, the university, Operabase.
- After larger changes, use **Request indexing** again. Being listed cannot be forced and can take from days to weeks.

## Sources

- Google: [robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/create-robots-txt), [site names](https://developers.google.com/search/docs/appearance/site-names), [icons](https://developers.google.com/search/docs/appearance/favicon-in-search), [verification](https://support.google.com/webmasters/answer/9008080)
- Bing: [import from Google](https://blogs.bing.com/webmaster/september-2019/Import-sites-from-Search-Console-to-Bing-Webmaster-Tools); [DuckDuckGo sources](https://duckduckgo.com/duckduckgo-help-pages/results/sources/)
- Yandex: [verification](https://yandex.com/support/webmaster/en/service/rights.html), [sitemap](https://yandex.com/support/webmaster/en/indexing-options/sitemap.html); Seznam: [help](https://o-seznam.cz/napoveda/vyhledavani/en/)
