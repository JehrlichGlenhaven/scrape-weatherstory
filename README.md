# GSC Weather Channel — NWS Weather Story Edition

This is a copy of the main GSC Weather Channel with an added feature: it loads **all active Weather Story images** for the Philadelphia office straight from the NWS API and rotates them with the live radar.

## What's different from the main version

- The live radar still animates as before.
- Every 30 seconds the radar is replaced by one of the NWS Weather Story images.
- It shows **every active story**, not just severe/flood. With no active stories, or if the API is down, the radar stays up.
- The rotation order is: **radar → image 1 → radar → image 2 → radar → image 3 → repeat**.
- Stories come from `https://api.weather.gov/offices/PHI/weatherstories` and are re-checked every 5 minutes, around the clock.
- When any NWS alert (watch, warning, advisory, or statement) covers one of the six cities, a color-coded banner appears under the header and cycles through the active alerts, most severe first. Each alert's headline crawls across the screen twice before the next one appears. Data comes from api.weather.gov, refreshes every 5 minutes, and the banner hides itself when nothing is active.
- The header and 7-day forecast ticker were enlarged (11vh and 23vh of screen height); the radar/current-conditions area is slightly smaller to make room.
- The dated `assets/YYYY-MM-DD/` folders are an archive from the old scraper. No new ones are added.

## Files to upload to GitHub

Upload these files to a new GitHub repository:

- `index.html`
- `logo.png`

## How to enable GitHub Pages

1. Create a new public repo on GitHub.
2. Upload all files above.
3. Go to **Settings → Pages**.
4. Source: **Deploy from a branch** → **main** → **/ (root)**.
5. Save.

## Old image scraper

`.github/workflows/scrape-weatherstory.yml` used to download the images on a schedule. The schedule is off; the workflow can still be run by hand from the **Actions** tab.

## Notes

- If the stories stop appearing, open the API address above in a browser to check that NWS is returning any.
