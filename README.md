# HVAC Site Survey

A single-page web app for HVAC / BMS site surveys in manufacturing plants. It runs in any laptop or phone browser and can be installed to the home screen and used offline.

**What it captures**

- **Pre-assessment info:** project scope, objective, pain points, remarks
- **Survey:** per area, whether a PLC is present (brand, model, protocol, I/O modules with brand, product number, quantity), plus HVAC equipment and sensors with quantity, brand, product number and communication protocol
- **Summary:** totals by equipment type, brand and protocol, PLCs found, I/O modules, and the pre-assessment answers

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS, JavaScript) |
| `manifest.webmanifest`, `icon*.png`, `icon.svg` | Home-screen install (PWA) |
| `sw.js` | Offline cache |
| `.nojekyll` | Tells GitHub Pages to serve files as they are |

## Deploy on GitHub Pages

1. Create a new repository on GitHub, for example `hvac-site-survey`.
2. Upload every file in this folder to the repository root, including `.nojekyll`. Or from a terminal:
   ```bash
   git init
   git add .
   git commit -m "HVAC site survey app"
   git branch -M main
   git remote add origin https://github.com/<your-user>/hvac-site-survey.git
   git push -u origin main
   ```
3. In the repository, open **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose branch **main** and folder **/ (root)**, then save.
4. After a minute or two the site is live at `https://<your-user>.github.io/hvac-site-survey/`.

## Use on a phone

Open the site URL, then use **Share → Add to Home Screen** (iPhone) or **Install app** (Android Chrome). Load the page once with a connection; after that it works offline on site.

## Things to know

- **Survey data stays on the device.** Entries are saved in each browser's local storage, so a phone and a laptop do not share data and clearing browser data erases it. Use **Copy for Excel** at the end of each survey to keep a copy.
- **The repository is public on a free GitHub plan,** so anyone with the link can open the app. The app holds no client data and never uploads anything, so nothing from your surveys is in the repository. Do not commit client information to it.
- **Updating the app:** replace `index.html`, then change `V` at the top of `sw.js` (for example `hvac-survey-v2`) so phones pick up the new version.
