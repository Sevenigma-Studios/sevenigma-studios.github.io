# Sevenigma Studios portfolio

A responsive, static portfolio for Sevenigma Studios. It uses plain HTML, CSS and JavaScript and can be hosted on GitHub Pages without a build step.

## Publish at the free GitHub Pages address

The site belongs to the **Sevenigma-Studios** GitHub organization. Its user-site repository is `sevenigma-studios.github.io`, making the site available at `https://sevenigma-studios.github.io/` after deployment.

1. Use the **public** repository `Sevenigma-Studios/sevenigma-studios.github.io`.
2. Add the contents of this folder to the repository root and push them to the `main` branch.
3. In the repository, open **Settings → Pages** and set the publishing source to **GitHub Actions**.
4. The workflow at `.github/workflows/deploy.yml` publishes the root files on every push to `main`. Check the **Actions** tab for the first deployment.

The first release should confirm the project descriptions and concept labels. No personal email address is included.

## Later: connect a custom domain

Set the custom domain in **Settings → Pages**, then add the DNS records GitHub provides at the domain provider. Keep the GitHub Pages address available while DNS propagates.
