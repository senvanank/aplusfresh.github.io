# aplusfresh.github.io
APlus Fresh

This repository is the working official website for APlus Fresh (អេផ្លើសហ្រ្វេស), served by GitHub Pages at https://aplusfresh.github.io/. The previous domain aplusfreshshop.com is currently unavailable, so this site is the public source for the shop name, address, phone, hours, FAQ, and contact details.

## Point a custom domain later

When aplusfreshshop.com (or another domain) is ready:

1. In the domain DNS, add GitHub Pages records:
   - Apex (`aplusfreshshop.com`): `A` records to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`.
   - `www`: `CNAME` to `senvanank.github.io`.
2. In the GitHub repository, open **Settings → Pages** and set the custom domain. Wait for DNS to verify, then enable HTTPS.
3. Add a `CNAME` file at the repo root containing only the domain name. That file is not included yet.
4. After the custom domain works, update canonical URLs, Open Graph URLs, `sitemap.xml`, `robots.txt`, `llms.txt`, and JSON-LD `@id` / `url` values from `https://aplusfresh.github.io/` to the custom domain.

Do not add the `CNAME` file until DNS is ready.
