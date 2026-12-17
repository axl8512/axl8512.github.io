# Jeevadharsan B — Personal Portfolio

A clean, responsive static portfolio built with HTML, CSS, and JavaScript, ready to host on **GitHub Pages**.

## Add Your Photo & Resume PDF

Create an `assets/` folder (or place files inside `portfolio/assets/`):

1. **Profile Photo**: Save your photo as `assets/profile.jpg` (until added, the card displays a clean `JB` avatar).
2. **Resume PDF**: Save your resume PDF as `assets/resume.pdf` so the **Download Resume** button opens it directly.

> Tip: Also update the LinkedIn link in `index.html` with your exact LinkedIn profile URL if your handle differs from `Jeevadharsan B`.

## Preview Locally

You can open `index.html` directly in a browser, or run a local server inside `portfolio/`:

```powershell
npx serve .
```

## Host on GitHub Pages

1. Create a new GitHub repository (for example, `portfolio` or `<your-github-username>.github.io`).
2. Initialize git inside the `portfolio/` folder and push to `main`:

```powershell
cd portfolio
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/<your-github-username>/<repo-name>.git
git push -u origin main
```

3. On GitHub, go to **Settings → Pages**:
   - Under **Build and deployment**, select **GitHub Actions** (the included `.github/workflows/pages.yml` handles deployment automatically), **or** choose **Deploy from a branch** → `main` → `/ (root)`.
4. Wait ~1 minute and your site will be live at:
   - `https://<your-github-username>.github.io/<repo-name>/` (or `https://<your-github-username>.github.io/` if named `<your-github-username>.github.io`).
