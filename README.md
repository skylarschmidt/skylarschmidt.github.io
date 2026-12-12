# Skylar Schmidt | Independent Research

A static, responsive GitHub Pages website. No build system, JavaScript, external fonts, or paid services are required.

## Publish
1. Extract the ZIP. Upload `index.html`, `styles.css`, and `growth-equilibrium.pdf` to the root of your existing GitHub Pages repository (or the folder configured as your Pages source). Keep all three together, with exactly these lowercase names.
2. Commit changes. If necessary, in repository Settings → Pages, choose Deploy from a branch, `main`, `/ (root)` (or your existing Pages source).
3. Open the live Pages URL listed in Settings → Pages. Check that both PDF buttons work. Copy the live URL into your resume.

## Add a paper
Upload a new PDF using a short lowercase filename. In `index.html`, duplicate the `<article class="paper">` block in the research section, change the unique `id` and heading `id`/`aria-labelledby`, title, date, summary, paper details, and both PDF links. Edit or replace the inline illustration as appropriate. The shared CSS automatically styles the new entry.

## Customize
- Colors and fonts: variables at the top of `styles.css`.
- Author bio and research interests: edit the relevant sections of `index.html`.
- No contact details are invented. Add your actual LinkedIn or email if you want to make them public.

The included PDF is the exact nine-page file supplied in the latest message, renamed for a clean URL. It contains four main case studies and 29 references. Verify citations and any employer publication requirements before public release. In particular, the PDF's reference [8] appears to describe Carrefour/PepsiCo while the inline claim concerns Tesco/Kraft Heinz; check the reference before posting.
