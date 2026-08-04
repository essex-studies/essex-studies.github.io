# e-Portfolio — University of Essex Online

Static e-portfolio site (plain HTML/CSS, no build step), structured per the UoEO
e-portfolio guidance: About Me, one page per module (learning outcomes, artefacts
with feedback, reflection, meeting notes), and a professional skills matrix with
an action plan.

## Publishing (GitHub Pages)

1. This repository should be named `<organisation>.github.io`.
2. Upload all files from this folder to the repository root (branch `main`).
3. Settings → Pages → Build and deployment → Source: **Deploy from a branch**,
   Branch: **main**, folder **/ (root)** → Save.
4. The site appears at `https://<organisation>.github.io` within a minute or two.

## Maintaining

- Yellow **TODO** blocks mark places that need personal text — delete each block
  after filling in the real content.
- For summative submissions from the portfolio (per UoEO guidance): create a
  branch of the module section being submitted, and configure the Pages source
  accordingly when asked.
- Add a new `<module>.html` page per module (copy `fop.html` as a template) and
  link it from `index.html` and the nav of every page.
