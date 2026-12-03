# Persona Switch Setup

Standalone export of the Persona Switch setup guide. Everything (fonts, icons, animations, scripts) is inside `index.html`. There is no build step.

## Publish on GitHub Pages

1. Create a new repository on GitHub (public, or private on a paid plan).
2. Upload `index.html` and `.nojekyll` to the root of the `main` branch.
3. Go to **Settings > Pages**. Under **Build and deployment**, pick **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Notes

- Setup progress is saved in each visitor's browser (localStorage key `ps.guide.v1`). The "Start over" button clears it.
- The "Download the extension" button points to the SharePoint share link set in `CONFIG.downloadUrl` near the top of the script. Viewers need access to that SharePoint file. To host the zip yourself, add `persona-switch.zip` to the repo and change that value to `persona-switch.zip`.
- The page links out to Google Voice, Genesys Cloud, and an email link to julie.kim@genesys.com. Nothing else is loaded from the internet.
