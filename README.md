Premium Lifetime — Deploy package
====================================

Included files:
- index.html                 (main site you can deploy)
- original.html              (the original uploaded file)
- README.md                  (this file)

Local source file (uploaded by you):
- /mnt/data/premium_lifetime_payment.html

How to deploy
-------------
1) GitHub Pages:
   - Create a new repo, push the contents of this folder.
   - In repo Settings -> Pages, set source to `main` branch and `/ (root)` or `gh-pages` branch.
   - Your site will be available at https://<your-username>.github.io/<repo-name>/ within a minute.

2) Netlify:
   - Drag & drop this zip or folder into Netlify's "Sites" area or connect a repo.
   - Netlify will auto-deploy and provide a URL.

3) Vercel:
   - Import the folder as a project (or push to a git repo and import).
   - Vercel auto-detects static sites and deploys.

Open locally
-------------
- You can open `index.html` locally in your browser.
- Or unzip and serve with a simple static server, e.g.:
  python3 -m http.server 8000
  then open http://localhost:8000

Notes
-----
- The uploaded original file path is included above: /mnt/data/premium_lifetime_payment.html
- If you want custom domain, forms, or email collection added, tell me and I'll update the package.
