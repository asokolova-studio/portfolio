# Alexandra Sokolova — Portfolio

GitHub Pages target: **https://asokolova-studio.github.io/portfolio/**

## Before publishing

The HTML has been adapted for GitHub Pages and now uses local paths in `assets/`. The uploaded HTML did not include the original image/video binaries, so the site still needs those media files before it will display correctly.

Use `PORTFOLIO_ASSET_MANIFEST.csv` to match each original media file to the exact filename expected in `assets/`. There are 407 referenced assets in the manifest, including stills, videos, runtime preview images, and video posters. The 5 detected videos are mapped to `.mp4`; still images are mapped to `.jpg`.

## Publish

1. Unzip the package.
2. Put the original media files in `assets/`, matching the manifest filenames.
3. Upload `index.html`, `README.md`, `PORTFOLIO_ASSET_MANIFEST.csv`, `.nojekyll`, and the complete `assets/` folder to the **root** of the `portfolio` repository.
4. In the repository, open **Settings → Pages**. Choose **Deploy from a branch**, select `main` and `/(root)`, then save.
5. GitHub Pages should publish the site at the target URL above.

## Public/private controls

The public build intentionally excludes the Quest/change log, text editor, add-project controls, and drag-to-rearrange controls. GitHub Pages is a public static host, so private owner controls cannot be safely protected inside client-side HTML. Keep any owner-only editing tools in a private local copy or use a server with authentication.

## Changes

- Updated the mobile tab animation to use a shorter movement and gentle stagger.
- Reduced the overshoot and added a subtle sequence to desktop tab resizing.
- Removed the private Quest, editing, and rearranging UI from the public build.
- Updated the resume with the GitHub Pages portfolio URL and a Download PDF button.
- Converted original `/_blob/` references to local `assets/` paths.
