# Portfolio — GitHub Pages deployment

This portfolio is a self-contained static website. It does not require a framework, package installation, build command, or server-side runtime.

## Deploy with GitHub Pages

1. Open your GitHub repository (`Mushfiq004-Aust/Portfolio`).
2. Upload `index.html`, `README.md`, and `.nojekyll` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and the `/(root)` folder, then click **Save**.
6. Wait ~30–60 seconds for the deployment to finish. Your site will be live at `https://mushfiq004-aust.github.io/Portfolio/`.

## Included Resume PDF

- Your trimmed 1-page US Letter resume PDF (`Mushfiqur_Rahman_Sajid_3.pdf`, with all original Microsoft Word Calibri fonts and clickable links intact) is embedded directly inside `index.html`, so **Download resume ↓** downloads this exact file with zero extra files required.
- Whenever you want to swap in a newer PDF later without editing `index.html`, upload your PDF to the repository root named `Mushfiqur_Rahman_Sajid_Resume.pdf` — the site automatically detects and serves it.
