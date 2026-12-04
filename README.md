# Portfolio — GitHub Pages deployment

This portfolio is a self-contained static website. It does not require a framework, package installation, build command, or server-side runtime.

## Deploy with GitHub Pages

1. Open your GitHub repository (`Mushfiq004-Aust/Portfolio`).
2. Upload `index.html`, `README.md`, and `.nojekyll` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and the `/(root)` folder, then click **Save**.
6. Wait ~30–60 seconds for the deployment to finish. Your site will be live at `https://mushfiq004-aust.github.io/Portfolio/`.

## Updating Your Resume PDF Anytime

- The latest resume (`Mushfiqur_Rahman_Sajid_2.pdf`) is already embedded inside `index.html`, so **Download resume ↓** works immediately with zero extra files.
- Whenever you want to swap in a newer PDF later without editing `index.html`, simply upload your PDF to the repository root named `Mushfiqur_Rahman_Sajid_Resume.pdf` — the site automatically detects and serves it.
