# Ali Hassan — Portfolio

A responsive, static personal portfolio built with HTML, CSS and vanilla JavaScript. It is designed for GitHub Pages and requires no paid hosting, build tools or JavaScript framework.

## Files
- `index.html` — all portfolio content and structure
- `styles.css` — responsive visual design
- `script.js` — mobile navigation, reveal animations and current year
- `assets/` — place your real profile photo and supporting documents here

## Publish to the existing GitHub Pages repository

1. Download and unzip this package.
2. Open https://github.com/alihassanmaitla/portfolio
3. Choose **Add file → Upload files**.
4. Upload `index.html`, `styles.css`, `script.js` and the `assets` folder contents to the repository root.
5. Commit the changes to the `main` branch.
6. Wait a minute or two, then visit https://alihassanmaitla.github.io/portfolio/

Uploading these files replaces the current site files with this redesigned version. Keep a local backup of your existing `index.html` first.

## Add your real profile photo
The hero currently uses a designed initials placeholder, not a fabricated portrait. To add your photo:
1. Put a cropped portrait at `assets/profile.jpg`.
2. In `index.html`, replace the `<div class="portrait-placeholder"> ... </div>` inside `.portrait-frame` with:
   `<img class="profile-photo" src="assets/profile.jpg" alt="Portrait of Ali Hassan">`
3. Add this to `styles.css`:
   `.profile-photo{width:100%;height:100%;object-fit:cover;border-radius:170px 170px 7px 7px}`

## Before public launch: verify these details
- Confirm the exact PRG job title and employment start date.
- Add exact Soloinsight internship dates.
- Confirm the official IFRC award/recognition name from the certificate.
- Confirm the Guinness record's exact official wording and evidence URL.
- Add LinkedIn profile URL if you want it displayed.
- Add certificate scans/photos and project evidence only where you have permission to publish them.
- Confirm the home tutoring subjects and dates if you want more detail.
- English is marked as self-assessed working proficiency; replace with a formal level only if you have a test or certificate.

## Accuracy notes
The project concepts section is explicitly labelled as ideas in development. It does not claim that proposed concepts are launched software or deployed tools. The contact form has intentionally been replaced with a direct email link because a static GitHub Pages site cannot securely process form submissions without a third-party service.


## Personal portrait added
The selected portrait is saved as `assets/profile.webp` and is already connected in `index.html`.
When updating GitHub Pages, upload the complete `assets` folder as well as `index.html`, `styles.css`, and `script.js`. Keep the folder name and file name exactly as shown.
