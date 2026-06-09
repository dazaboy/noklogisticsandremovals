# NOK LOGISTICS & REMOVALS — Website

This repository contains the static website for NOK LOGISTICS & REMOVALS.

Quick deploy to GitHub (one-time setup):

1. Create a new repository on GitHub (e.g., `nok-logistics-website`).
2. On your local machine (in this project folder), run:

```bash
git init
git add .
git commit -m "Initial site import"
git branch -M main
git remote add origin git@github.com:YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

3. The included GitHub Actions workflow `.github/workflows/deploy.yml` will automatically deploy the site to GitHub Pages when you push to `main`.

Notes:
- If you prefer deploying to the `gh-pages` branch instead, let me know and I can add an alternate workflow using `peaceiris/actions-gh-pages`.
- To publish from the repository root, enable GitHub Pages in the repo Settings → Pages and select "GitHub Actions" as the source (the workflow above uses Actions to deploy).

Netlify deployment (GitHub -> Netlify)
-----------------------------------

You can deploy this site to Netlify directly from GitHub. Two options are provided:

1) Connect via Netlify UI (recommended for new users)
	- In Netlify, choose "New site from Git" and connect your GitHub account and the repository.
	- Configure the build/publish settings (this is a static site; publish directory is the repository root `/`).

2) Deploy via GitHub Actions + Netlify CLI (automated)
	- This repository includes `.github/workflows/deploy_netlify.yml` which will deploy on push to `main` using `netlify-cli`.
	- Before using it, add these repository secrets in GitHub:

	  - `NETLIFY_AUTH_TOKEN`: your Netlify personal access token (create in Netlify User Settings → Applications → Personal access tokens).
	  - `NETLIFY_SITE_ID`: the target Netlify site ID (found in your site settings or via `netlify sites:list`).

	- Once secrets are set, pushing to `main` will trigger the workflow and deploy the site.

Example: create a token locally with Netlify CLI and get site id (optional):

```bash
# install netlify-cli locally if you don't have it
npm install -g netlify-cli

# login and create a personal token (opens browser)
netlify login

# (optional) create a new site and get its id
netlify sites:create --name nok-logistics-website
netlify status
```

Notes:
- Using GitHub Actions requires storing the token and site id as GitHub Secrets. Keep tokens private.
- If you'd like, I can switch the workflow to publish to `gh-pages` instead or help create the Netlify site and configure secrets for you.
