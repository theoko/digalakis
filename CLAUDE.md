---
project: digalakis
type: static-site
status: active
version: 0.3.0
---

# digalakis

One static page, served by GitHub Pages at https://theoko.github.io/digalakis/. It is Theo's own plan for asking about a research-assistant role in trustworthy AI at BU Questrom: three papers to read, three questions, how the professor asks RAs to apply, the steps and the open decisions.

## NON-NEGOTIABLES

- `videos/` is generated: rebuild lessons in `~/digalakis-course` (`sh build.sh` for lessons L1–L5, `sh build.sh P1 P2 P3` for the paper lessons from `papers.json`, then `python3 -I publish.py`), then rebuild the page. Never edit the mp4s or `course.json` by hand.

- `index.html` is generated locally by a build script. Edit the script and rebuild; do not hand-edit `index.html`.
- Quotes are cut from saved copies of their sources by that script. Do not retype them.
- Keep the page noindex and keep the line saying it is not affiliated with BU or the professor. No photos, logos or contact details of the professor; link to his homepage.
- Deploy is GitHub Pages from `main` at `/`. No build step on GitHub and no secrets here.
