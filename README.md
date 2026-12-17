# ShiftCycle Web

Free, static, browser-based work schedule planner. No account, backend, or subscription is required.

## Run locally
Open `index.html` in a modern browser, or serve this folder with any static web server.

## Included features
- Multiple saved schedules stored locally in the current browser.
- Common rotations including 5-on/2-off/5-on/3-off, 2-2-3, 4-on/4-off, 3-on/4-off, 4-on/3-off, 6-on/1-off, 7-on/7-off, 14-on/7-off, and custom patterns.
- Overnight shifts (for example, 7 PM to 7 AM).
- Workday, day-off, holiday, and vacation overrides.
- Total workdays, days off, scheduled hours, current-week hours, current-month hours, and estimated hours over 40 in the current week.
- Weekly, biweekly, semimonthly, and monthly pay-period summaries.
- `.ics` calendar export and CSV export.

## Publish / update with GitHub Pages
1. Open your GitHub `shiftcycle` repository.
2. Upload the new `index.html` to the repository root, replacing the existing file.
3. Commit the change to the `main` branch.
4. GitHub Pages will redeploy the site, usually within a few minutes.

## Privacy and limitations
- Saved schedules use browser localStorage on the current device/browser. They do not sync between devices and may be removed if browser data is cleared.
- Calendar export downloads an `.ics` file for importing into Apple Calendar, Google Calendar, or Outlook. It does not directly write to the phone calendar.
- Weekly overtime is an estimate of scheduled hours above 40 in the current calendar week; it is not a payroll calculation and does not account for jurisdiction-specific overtime rules, breaks, or employer policies.
- Pay-period summaries are schedule estimates based on the selected pay frequency and anchor date. Confirm the anchor date with your actual payroll calendar.
- Test calendar files in the target calendar before relying on them for work.


## Installable app / offline support (PWA)
The site now includes a web app manifest, install icons, and a service worker for offline use after the first successful visit. On supported Android/desktop browsers, use the **Install ShiftCycle** button or the browser's Install option. On iPhone/iPad, open the site in Safari, tap Share, then **Add to Home Screen**. GitHub Pages serves the site over HTTPS, which is required for service workers.

### Upload these files to the root of the GitHub repository
- `index.html` (replace the existing file)
- `manifest.webmanifest`
- `service-worker.js`
- `icons/icon-192.png` and `icons/icon-512.png` (keep both inside an `icons` folder)

After committing, wait for GitHub Pages deployment to succeed, then open the site online once. Offline access becomes available after the service worker has installed and cached the app. Browser storage and saved schedules remain local to that browser/device; offline caching does not sync schedules between devices.

## Help Center and FAQ
The website includes a Help section with setup steps and a FAQ covering saved schedules, overnight shifts, exports, iPhone installation, offline use, and estimate limitations.
