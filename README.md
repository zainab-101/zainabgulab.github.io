
# Zainab Gulab – Portfolio (GitHub Pages)

A single-page portfolio served directly from GitHub Pages.

## Deploy on GitHub (No Terminal)

1. Create a **new repository** on GitHub (e.g., `zainab-portfolio` or `yourusername.github.io`).
2. Upload these files: `index.html` and `.nojekyll`.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source = Deploy from a branch**.
5. Choose **Branch = main** and **Folder = /(root)**, then **Save**.
6. After the build finishes, your site will be live at:
   - `https://<your-username>.github.io/` (if the repo is named `<your-username>.github.io`), or
   - `https://<your-username>.github.io/<repo-name>/` (for other repo names).

## Deploy with Git (Optional)

```bash
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo>.git
git push -u origin main
```

Then enable Pages in **Settings → Pages** as above.

### Notes
- `.nojekyll` ensures the site serves exactly as-is.
- Update content by editing `index.html` and pushing a new commit.
- To add a custom domain later, configure it in **Settings → Pages** and follow the DNS instructions.
