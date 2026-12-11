# Vishnupradap M R S — Developer Portfolio

A responsive, animated personal portfolio built with plain HTML, CSS and JavaScript. No framework or build step is required.

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a browser, or run a local server from this folder:
   ```bash
   python3 -m http.server 8000
   ```
3. Visit `http://localhost:8000`.

## Deploy to Vercel
### Option A — GitHub (recommended)
1. Create a new GitHub repository, for example `vishnupradap-portfolio`.
2. Upload `index.html`, `style.css`, `script.js`, and this README to the repository root.
3. Sign in to Vercel and choose **Add New → Project**.
4. Import the repository.
5. Set Framework Preset to **Other**. Leave Build Command and Output Directory empty (or use `.` as the output directory).
6. Click **Deploy**.

### Option B — Vercel CLI
Install the Vercel CLI, sign in, then run this inside the extracted folder:
```bash
npm i -g vercel
vercel
```
Follow the prompts. For production deployment, run `vercel --prod`.

## Personalise before publishing
- Replace `YOUR_EMAIL@example.com` in the contact button in `index.html` with your real email address.
- Replace the generic GitHub and LinkedIn profile links in the hero section with your profile URLs.
- Add your actual resume PDF and link it from the hero or contact section if you want a resume download.
- Confirm the CGPA and internship dates before publishing. The current portfolio uses the latest details previously shared in conversation.
- Add project repository/demo URLs where available. The project cards currently link to the contact section rather than inventing repository URLs.

## Files
- `index.html` — page structure and portfolio content
- `style.css` — responsive layout, visual styling and animations
- `script.js` — mobile navigation, scroll reveals, typewriter effect, counters and ambient particles
