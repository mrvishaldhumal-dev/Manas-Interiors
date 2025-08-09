Mana's Interiors - Static Website
----------------------------------
This is a simple, responsive static website for an interior design firm called "Mana's Interiors".
Files:
- index.html
- styles.css
- script.js
- assets/ (placeholder images)

How to preview locally:
1. Unzip the package.
2. Open index.html in a browser (or run a simple http server: `python -m http.server`).

How to publish:
- GitHub Pages:
  1. Create a new GitHub repo and push these files to the `main` branch.
  2. In repo Settings -> Pages, select `main` branch and `/ (root)` then Save.
  3. Your site will be published at https://<your-username>.github.io/<repo-name> within a minute.

- Netlify:
  1. Create a Netlify account.
  2. Drag & drop the unzipped folder into Netlify's "Sites" (or connect the GitHub repo).
  3. Netlify will provide a live URL.

Customization tips:
- Replace placeholder images in /assets with your project photos.
- Replace the mailto in the contact form with a proper form endpoint (Formspree, Netlify Forms, or your backend).
- Update branding colors in styles.css root variables.
