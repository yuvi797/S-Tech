# SEO deployment
Canonical host assumed from the browser redirect screenshot: https://stechinterior.store (non-www). Verify Vercel redirects www to this host before deployment. Existing analytics ID, contact details, assets and styling retained. Homepage is a single-page React site; sitemap contains only its real URL, not anchor fragments.

1. Replace corresponding repository files with this archive (do not overwrite unrelated newer changes).
2. Run npm ci and npm run build. Deploy via existing Vercel project (Vite, output dist).
3. Open https://stechinterior.store/sitemap.xml and /robots.txt; verify both use .store.
4. Submit https://stechinterior.store/sitemap.xml in Search Console. Inspect https://stechinterior.store/ and request indexing after live test.
5. Monitor Search Console impressions, clicks and average position for uPVC queries. Ranking is not guaranteed.

Changes: title, description, canonical, social metadata, LocalBusiness JSON-LD with existing contact details, sitemap, robots, hero copy, visible mobile text, window buying guide, image alt cleanup, main landmark and map title. Removed unsupported #1 claim and placeholder schema telephone. No live deployment, performance measurement, competitor audit or backlink creation performed. Build not verified: dependencies unavailable in offline npm cache. Existing design structure retained; visible headline and new guide change content/layout. Confirm business claims and canonical host before publishing.
