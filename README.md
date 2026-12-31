# Travis Green — website draft
Static, domain-independent website for GitHub Pages. No build step or runtime dependencies.
## Preview
Open index.html in a browser, or run a local HTTP server in this directory. About, principles, résumé, apps and contact are separate pages; the Apps sidebar opens dedicated app pages. The standalone review preview simulates those page transitions in a single portable file.
## Deploy after approval
1. Create or choose a public GitHub repository such as spidrweb.github.io.
2. Commit all files in this folder to its main branch.
3. Settings → Pages → Deploy from a branch → main / (root). Wait for the default github.io site to work.
4. Verify the custom domain in GitHub, then configure the custom domain and web-hosting DNS records. Preserve existing MX, SPF, DKIM, DMARC and other email records. Do not disconnect Google Sites until reviewed.
## Content review before publishing
- Review the modernized Core Operating Principles, which retain the seven original lessons and add AI with purpose.
- Verify that the December 3 résumé version is the one intended for public display. Phone number omitted; LinkedIn URL updated to askgtravis. Check that employer-specific details are suitable for public access.
- Confirm app title spelling; CaffeineBar and Jantor are not yet released. No fake links or files.
- When a real GitHub Release exists, replace each disabled download button on each dedicated app page with the verified release asset URL, and update the status. Add version, screenshots and release notes.
- No domain name is hardcoded into internal navigation. Update a custom domain after any future migration.

- About includes a public-facing, two-page résumé PDF in `assets/Travis-Green-Resume.pdf`, generated from the current website draft. Replace that PDF when updating the résumé.

- The contact form submits directly to the configured Web3Forms form via its browser-side API. It keeps the visitor on the page, reports success only after the API confirms submission, and includes a honeypot for basic spam prevention. Verify the registered notification address and test delivery after publishing.
- sLidebar v0.3 is listed as in development; add a release asset when available.

<!-- Trigger a fresh GitHub Pages deployment. -->
