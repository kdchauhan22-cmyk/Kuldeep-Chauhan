# Dr. Kuldeep Chauhan — Academic Website

A static, single-page site built from Dr. Chauhan's CV, ready to publish on GitHub Pages.

## What's inside

```
index.html                         → the whole page
style.css                          → all styling (colors, type, layout)
script.js                          → scroll-reveal animation + footer year
assets/
  Dr_Kuldeep_Chauhan_CV.pdf        → downloadable CV (linked from the "Download CV" button)
  img/
    profile.jpg                    → portrait (extracted from the CV)
    favicon.svg                    → browser tab icon
```

No build step, no dependencies to install — it's plain HTML/CSS/JS. Fonts (Fraunces,
IBM Plex Sans, IBM Plex Mono) load from Google Fonts over the network.

## Publish it on GitHub Pages

1. Create a new GitHub repository (public), e.g. `kuldeep-chauhan-site`.
2. Upload every file in this folder to the repository, keeping the folder structure
   (`assets/` must stay a subfolder).
   - Easiest: on the repo page, click **Add file → Upload files**, then drag in
     `index.html`, `style.css`, `script.js`, `README.md` and the `assets` folder.
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Pick branch `main` and folder `/ (root)`, then **Save**.
6. GitHub will publish the site at:
   `https://<your-username>.github.io/<repository-name>/`
   (it can take a minute or two to go live after the first deploy).

## Editing content later

- All text lives directly in `index.html` — search for the relevant heading
  (e.g. "PUBLICATIONS", "TEACHING EXPERTISE") and edit the surrounding HTML.
- Colors and spacing are controlled by CSS variables at the top of `style.css`
  (the `:root { ... }` block) — change a value there to restyle the whole site.
- To swap the CV file, replace `assets/Dr_Kuldeep_Chauhan_CV.pdf` with a new PDF
  of the same filename (or update the `href` in the "Download CV" button in
  `index.html`).
- To swap the photo, replace `assets/img/profile.jpg` with a new image (keep the
  same filename, or update the `src` attribute in the hero section).

## Notes on privacy

The site omits the home address and date of birth listed on the original CV, since
those aren't necessary for a public academic page. Everything else — career history,
education, publications, the book chapter, the patent, teaching areas, and
references — is included. Feel free to trim further before publishing.
