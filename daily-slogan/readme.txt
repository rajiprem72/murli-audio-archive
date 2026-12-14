# Shiv Gyan Murli – Daily Raja Yoga Slogan starter

## Files
- `admin.html`: Admin landing page.
- `manage.html`: Create/edit/delete slogans in this browser and export `slogans.json`.
- `preview.html`: Preview a slogan by date and language.
- `index.html`: User-facing daily slogan page.
- `data/slogans.json`: Published content used by the live page.

## Deploy
Upload the complete `daily-slogan` folder to your GitHub Pages repository. Keep the folder structure intact. Open `daily-slogan/index.html` through the deployed HTTPS URL.

## Publish workflow in this starter
1. Open `manage.html` on the deployed site.
2. Add or edit slogans.
3. Click **Export slogans.json**.
4. Replace `data/slogans.json` in the GitHub repository with the downloaded file and commit it.
5. The public `index.html` page will read the updated JSON.

## Important limitations
- This is a static website starter. The manage page stores edits in the current browser's localStorage and exports JSON. It does NOT securely publish to GitHub or share browser-local edits with other users.
- Do not put GitHub personal access tokens, Firebase service-account credentials, or other secrets in these HTML files.
- Secure multi-user admin login and automatic GitHub publishing require a trusted backend (for example, a Firebase Cloud Function or another server-side service).
- Daily push notifications at 07:00 Asia/Kolkata are NOT implemented by these four pages. They require Firebase Cloud Messaging plus a one-time Android app integration to register devices and receive notifications. A scheduled backend must trigger the send.
- For reliable date selection, host this on HTTPS (GitHub Pages) rather than opening files directly from disk.
