# Academic & Creative Portfolio

A responsive, static portfolio website designed for Cloudflare Pages.

## Files
- `index.html` — page content and structure
- `styles.css` — visual styling and responsive layout
- `script.js` — mobile navigation and current year

## Customize before publishing
1. In `index.html`, replace every placeholder such as `Your Name`, `[your major]`, and `your.email@example.com`.
2. Replace the sample project titles and descriptions with your own work.
3. Add your resume PDF to the root of this repository and name it `resume.pdf`.
4. Update the LinkedIn and Instagram links to your own profiles (or remove them).
5. Change the page title and description for your name and portfolio.

## Deploy with Cloudflare Pages
1. Push these files to your GitHub repository.
2. In Cloudflare, choose **Workers & Pages** → **Create application** → **From Git repository**.
3. Select this repository.
4. For a plain HTML/CSS/JS site, leave the framework preset as **None**.
5. Leave the build command blank.
6. Set the build output directory to `/` (or leave it as the repository root if Cloudflare offers that default).
7. Deploy.

Cloudflare Pages will publish the site at a `*.pages.dev` address.
