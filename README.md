# Nesma Settouti — Academic website (preview)

Static HTML/CSS. No build step. This repository contains only material prepared for public review. All pages intentionally retain `noindex` until the launch is approved. A public repository and its preview are accessible to anyone: do not include internal CVs, confidential manuscripts, private data or credentials.

## Preview on GitHub Pages
1. The preview files are already in the root of `academic-website`. Keep `.nojekyll`.
2. In Settings > Pages, choose Deploy from a branch, `main` and `/ (root)`. Save. Inspect the displayed Pages URL. No custom domain yet.
3. Review the website on desktop/mobile, confirm all external links, job titles, project statuses, older citations, public-image permissions, and compare against the Google Sites archive. The legacy-path pages cover a first set of known public URLs, not a full inventory. Static HTML redirects are a compatibility measure, not server-side HTTP 301 redirects.
4. Only after approval, verify the custom domain in the GitHub account settings. Add `nesma.settouti.info` to the Pages settings, and change the appropriate existing DNS record with the DNS provider. Do not change nameservers, MX records, or unrelated subdomains. Keep the old configuration for rollback. Enable HTTPS after DNS validation.
5. At launch, remove the main pages' noindex directive, set final canonical URLs, create a sitemap, and submit it to Google Search Console. Check legacy links and add any missing redirect pages. Keep the original Google Sites backup.

No DNS records or existing Google Sites settings have been changed. The final site still needs approval of the portrait, figures and public CV. No bibliometric metrics are claimed.

Official documentation:
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages
- https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site