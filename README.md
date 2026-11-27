# Aadim Foundation website

Static site for GitHub Pages.

## Upload steps
1. Create a new repository on GitHub (for example `aadim-website`), public.
2. Click "Add file" > "Upload files" and drag in everything inside this folder
   (index.html, the other .html pages, the `assets` and `js` folders, and `.nojekyll`).
   Upload the contents of the folder, not the folder itself.
3. Commit the changes.
4. Go to Settings > Pages, set Source to "Deploy from a branch", choose branch `main` and folder `/ (root)`, then Save.
5. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

Open pages with relative links, so the site works from a repository sub-path.
