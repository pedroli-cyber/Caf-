# Café Aroma — Site

This is a small static site for the "Café Aroma" project.

How to publish on GitHub Pages (root of `main` branch):

1. Create a repository on GitHub (do not add a README there if you want to push this local repo as-is).
2. In your local project folder (`c:\Users\pedro\Music\cafe`) run these commands (replace `<your-repo-url>`):

```powershell
git remote add origin https://github.com/<your-username>/<repo>.git
git branch -M main
git push -u origin main
```

3. On GitHub, open the repository → Settings → Pages. Under "Build and deployment" select "Deploy from a branch", choose the `main` branch and the root (`/`) folder, then save. GitHub will give you a public URL (may take a minute).

Notes and tips
- Make sure your homepage file is `site_completo.html` or rename it to `index.html` if you want the repo root to serve it by default.
- If you want the site to open at the repo root URL (e.g., https://username.github.io/repo/), rename `site_completo.html` to `index.html`.
- If you prefer the site to be available at `https://username.github.io/` (user/organization site), push files to the `gh-pages` branch or the special `username.github.io` repository.
- After pushing, if images don't appear, verify filenames in `img/` and that paths in the HTML match.

If you want, I can rename `site_completo.html` to `index.html` for you and push the initial commit locally so you only need to add the GitHub remote and push.
