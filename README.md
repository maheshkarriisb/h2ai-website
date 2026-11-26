# H2AI — single-page website

A dependency-free static website built from the H2AI Dual Engine Strategy deck. No build command, npm, server, or paid template is required. The site uses semantic HTML, responsive CSS, inline vector illustrations, and vanilla JavaScript. The H2AI wordmark and icon are provisional design treatments, not an approved corporate logo.

## Preview locally
Open `index.html` in a browser after extracting the ZIP. Keep `styles.css`, `main.js`, and `assets/` next to it. Or run `python -m http.server 8000` from this directory and open `http://localhost:8000`.

## Before public launch
1. Confirm the company name, copy, colors, and provisional wordmark. Replace the favicon and wordmark if official brand assets are available.
2. Set `contactEmail` in `main.js` to the official H2AI inbox. Until then, the form explicitly runs in preview mode and prepares a local draft. When configured, it opens the visitor's mail application; it does not submit to a server. If actual web-based submissions are needed, integrate a form service, add a privacy notice covering processing/retention, and test delivery and spam protection. Review privacy/legal requirements for the live site. The included version has no tracking, cookies or network form submissions.
3. When the final URL is known, add a canonical link and `og:url` to `index.html`, an absolute `og:image` URL pointing to `assets/social-card.png`, and update the Twitter card to `summary_large_image`. Add the confirmed URL to the Organization JSON-LD and generate a one-page `sitemap.xml`; reference it in `robots.txt`. No fictitious URL is included.
4. Verify the official email, mobile navigation, site content, and HTTPS on the deployed site. Add actual LinkedIn/other social links only when confirmed.

## Publish with GitHub Pages
- Use a company-owned GitHub account/organization and a repository such as `h2ai-website`. GitHub Free supports Pages for public repositories; do not upload secrets or private source material.
- Upload the extracted website files (including the `assets` directory and `.nojekyll`) to the repository root on `main`. Do not upload the ZIP itself.
- Go to Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/ (root)` → Save.
- Open the GitHub Pages URL shown in Settings and check the site.
- Review GitHub Pages usage restrictions for commercial hosting before using it for a public company site. If the site becomes a commercial service, storefront or otherwise falls outside the allowed use, choose a commercial-friendly static host instead. This code is portable.

## Connect your GoDaddy domain
First verify the domain in GitHub, then set the custom domain under repository Settings → Pages. Follow GitHub's current DNS instructions at https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site and create the corresponding records in GoDaddy DNS. Keep existing mail-related MX/TXT records intact. Enable Enforce HTTPS after DNS is verified. Do not add guessed DNS records or move nameservers unnecessarily. No DNS change is made by this package.

## Files
- `index.html`: page content and metadata
- `styles.css`: visual design, responsive behavior and accessibility styling
- `main.js`: menu, enquiry draft behavior and contact configuration
- `assets/favicon.svg`: provisional favicon
- `assets/social-card.png`: social-sharing asset (configure absolute URL before launch)
- `robots.txt`: crawler instructions
- `.nojekyll`: disables Jekyll processing

## Verification
Chromium browser preview tested at 1440, 768, 390 and 320 CSS pixels: no horizontal overflow; section anchors, mobile menu and enquiry draft tested. The standalone preview embeds the same CSS and JS as the deployment files. Public deployment, email delivery, and cross-browser/device testing are still required.
