# PPS Games Studio

Static portfolio website for apps, games and experiments.

## Files
- index.html — public website
- admin.html — browser-based catalogue editor
- projects.json — public project catalogue

## Deploy with Cloudflare Pages
1. Connect this GitHub repository to Cloudflare Pages.
2. Select the `main` branch.
3. Leave build command empty.
4. Set build output directory to `/` (repository root).
5. Deploy.

## Add projects
1. Open your deployed site's `/admin.html` page.
2. Add/edit/delete projects and paste Google Drive public sharing links.
3. Click Export projects.json.
4. In GitHub, open projects.json, edit or replace its contents with the exported file, and commit.
5. Cloudflare Pages automatically rebuilds the site.

For Drive files, set General access to Anyone with the link. Google Drive may impose download limits and confirmation screens.

## Important
This no-backend editor is intentionally simple. It saves drafts in the current browser and exports a JSON file. It does not securely authenticate an administrator or write directly to GitHub. Do not put a GitHub personal access token in frontend code.
