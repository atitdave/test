# Atit Dave — SEO, AEO & GEO Strategist

Personal portfolio site for Atit Dave, built as a single static HTML page.

## 🚀 Live site

Once deployed, this site will be available at:

```
https://<your-github-username>.github.io/<repo-name>/
```

## 📁 Structure

```
.
├── index.html                  # The full site (HTML + CSS, no build step needed)
└── .github/workflows/static.yml # GitHub Actions workflow that auto-deploys to GitHub Pages
```

## 🛠 Deploying with GitHub Pages

1. Push this repo to GitHub (see steps below).
2. In your repo on GitHub, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions**.
4. Push to the `main` branch (or click **Run workflow** under the **Actions** tab) — the included workflow (`.github/workflows/static.yml`) will build and deploy the site automatically.
5. After the workflow finishes, your site will be live at the URL shown in the workflow run / under **Settings → Pages**.

## 📤 Pushing this repo to GitHub for the first time

```bash
cd repo
git init
git add .
git commit -m "Initial commit: portfolio site"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then enable GitHub Pages as described above.

## ✏️ Editing

The entire site lives in `index.html` — styles are inlined in a `<style>` block at the top, content is in the body. No build tools, frameworks, or dependencies required; just edit and push.

## 📬 Contact

- Email: atit.dave365@gmail.com
- LinkedIn: https://www.linkedin.com/in/atitdave365/
