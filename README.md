# George Mwaura Njoroge — Professional Driver Portfolio

A lightweight, accessible static portfolio for George Mwaura Njoroge. It presents verified driving experience, qualifications and future career interests without claiming unverified contact details or unavailable documents.

## Local preview

From this directory, run:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. The site has no package or build-step dependencies.

## GitHub Pages

1. Create a GitHub repository and add this project to its default branch.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the default branch and the `/(root)` folder, then save.
4. Wait for the Pages deployment to finish. GitHub will show the public URL in **Settings → Pages**.

All site assets use relative paths, so the portfolio works at a GitHub Pages project URL as well as a root domain. This workspace has no configured Git remote or existing repository; no public site URL is available yet.

## Upload from Chrome on Android

1. Sign in to <https://github.com> in Chrome.
2. In the browser menu, enable **Desktop site**.
3. Tap **Create repository** or open <https://github.com/new>.
4. Enter a public repository name, for example `george-mwaura-njoroge-portfolio`, and select **Public**.
5. Leave the repository empty by not adding a README, `.gitignore` or licence.
6. Create the repository.
7. Open **Add file → Upload files**.
8. Upload `index.html`, `style.css`, `script.js`, `README.md` and `.nojekyll` to the repository root.
9. Use **Create new file** to add `assets/route-illustration.svg` and `assets/favicon.svg`, because Android file selection may not preserve folders. Enter `assets/route-illustration.svg` as the filename, paste the file contents from this project, and commit.
10. Repeat for `assets/favicon.svg`.
11. Open **Settings → Pages**.
12. Under **Build and deployment**, select **Deploy from a branch**, choose `main`, choose `/(root)`, and save.
13. Wait for GitHub to report the Pages deployment. The public URL should appear at the top of the Pages settings.
14. Open that exact URL in Chrome and verify the page, mobile menu, contact links and assets. Do not treat a repository URL or a Pages settings page as public confirmation until the deployed URL returns HTTP 200 and displays the portfolio.

## Before publication

- Add genuine CV or portfolio PDFs to `assets/` and link them only after the files are present. The current page intentionally has no download buttons.
- Confirm certificate wording and document validity against the original records before using this page as a formal credential-verification source.

The page does not claim a C/C1 licence, PSV, heavy-truck or executive-driving experience. Further technical studies are identified as incomplete, and long-term career interests are explicitly separated from current experience.
