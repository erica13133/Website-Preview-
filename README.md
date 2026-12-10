# FAOM website preview

Static website preview for the Fintech Association of Malaysia.

## Pages

- `index.html` is the main FAOM homepage and site.
- `index-photo.html` opens the alternate photo-background hero concept.

## Local preview

Run a static web server from the repository root, then open the local URL it provides. No build step is required.

## Public preview

The included GitHub Actions workflow deploys the repository root to GitHub Pages whenever changes are pushed to `main`. After the repository is created, select **Settings → Pages → GitHub Actions** as the publishing source. GitHub Pages will then provide the public website URL.

The newsletter form is currently a visual preview and does not store or submit email addresses. The page loads member, supporter, event, font, and background media assets from external providers.
