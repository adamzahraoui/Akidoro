# Deployment to GitHub Pages

[Back to README](../README.md)

This repository builds a static Vite application. The production base is `/Akidoro/`; the development server uses the root path and port 5173.

## Verify locally

Use Node.js 22 to match the repository's deployment workflow.

```sh
npm ci
npm run check
npm test
npm run build
npm run preview -- --base /Akidoro/
```

Open the printed preview URL (with `/Akidoro/` as the base path). Confirm the app loads and its static assets resolve.

## Publish

1. Review the intended revision and merge it into the release branch.
2. In the repository's **Settings → Pages**, set the deployment source to GitHub Actions.
3. In **Actions → Deploy to GitHub Pages**, manually run the workflow for the intended branch.
4. Confirm both the build and deploy jobs succeed, then open the deployment URL from the workflow.

The current [workflow](../.github/workflows/deploy.yml) installs dependencies, runs type checks and tests, builds `dist`, uploads the Pages artifact and deploys it. It is manual-only; pushing a commit does not automatically publish the site. No frontend repository variables or server credentials are required.

If the deployed app loads without styles or assets, confirm the public URL uses the configured base and that the uploaded artifact is from the successful build. Browser data is origin-scoped, so make a [backup](data-and-backups.md) before moving to a different hostname.
