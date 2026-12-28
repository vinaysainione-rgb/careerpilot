# CareerPilot

A free, static, personal career workspace hosted with GitHub Pages.

## Current features
- Save job opportunities with title, employer, location, source, link, status and notes.
- Track saved, shortlisted, preparing, applied, interview, offer, rejected and on-hold roles.
- Open curated LinkedIn, Naukri and SEEK searches for the target markets.
- Export and import a JSON backup.
- Application submission remains manual and under the user's explicit approval.

## Privacy and limitations
The current edition stores opportunity records in the browser's local storage on the device/browser in use. It has no backend, account login, cloud sync, scheduled job scraping, or automatic application submission. Export backups regularly.

Search links are discovery shortcuts, not verified vacancies. Check every job's current status, employer legitimacy, visa sponsorship and relocation terms on the employer's official site.

## Deploy
GitHub Actions deploys the static site to GitHub Pages on every push to `main`. In repository Settings → Pages, set the build and deployment source to **GitHub Actions** if GitHub has not enabled it automatically.

## Free-only approach
The site uses static HTML, CSS and browser JavaScript. It does not require Supabase, Render, a paid API, or metered job-scraping automation.
