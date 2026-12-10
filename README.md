# Botong Qu — academic homepage

A clean, single-page English academic homepage for GitHub Pages: intro, five illustrated projects (overview · method · results), experience, awards and contact. Plain HTML + CSS, no build step, no JavaScript, no tracking. Project images are in `assets/img/`.

## Publish on GitHub Pages

1. Sign in to GitHub and create a **public** repository named **YOUR-USERNAME.github.io**, replacing `YOUR-USERNAME` with your actual GitHub username. Do not use your personal name unless it is also your GitHub username.
2. Extract the ZIP. Upload the **contents** of `botong-qu-homepage` to the repository's `main` branch. `index.html` must be at the repository root, not inside another folder. Include `styles.css` and `.nojekyll` (this empty file can be hidden by your file manager).
3. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then **Save**.
4. Wait for GitHub to finish deployment. Use the live URL shown in Pages settings. For this repository name, the URL will be `https://YOUR-USERNAME.github.io/`.
5. Open the live URL in a private/incognito browser window. Confirm that **Botong Qu** and **bqu2@jh.edu** are visible and that the email link works. Then use that live homepage URL for OpenReview registration. A repository URL, a downloaded file, and a local preview are not public homepage URLs.

You can also use an ordinary public repository, such as `academic-homepage`. With the same Pages settings, its URL will be `https://YOUR-USERNAME.github.io/academic-homepage/`. Relative asset links support either setup.

Official instructions: [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) and [Configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Preview locally

Open `index.html` directly in your browser. It works without a server or an internet connection. Resize the browser to see the mobile layout.

## Update your information

- Edit text in `index.html`; update the appearance in `styles.css`.
- To change the public email, replace **every** occurrence of `bqu2@jh.edu` in `index.html`, including the `mailto:` links. Update this README too.
- Each project is one `<article class="project">` in `index.html`: cover image, meta line, title, lead, Method/Results, stat chips and thumbnails.
- A Publications section is deliberately omitted. If you add one, use accurate citations and distinguish published/accepted work, preprints, and work under review.
- Add a CV, portrait, GitHub profile, or scholar profile only when you have the actual files or verified URLs. No placeholder profile links are included.
- Dates, internship responsibilities beyond autonomous parking, project outcomes, publication claims, and additional credentials have not been invented.

After changes, commit to `main`; GitHub Pages will redeploy the site.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Homepage content |
| `assets/img/` | Project figures and diagrams |
| `styles.css` | Responsive layout, focus styles, reduced-motion and print support |
| `.nojekyll` | Serves the static files without Jekyll processing |
| `README.md` | Setup and editing instructions |

The site is prepared for publication but is not yet hosted. GitHub Pages deployment and OpenReview's review of the homepage happen separately.
