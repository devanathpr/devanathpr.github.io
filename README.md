# devanathpr.github.io

Personal academic website for Devanath P R — Scientific Assistant (Library) at ICTS-TIFR, Bangalore, and doctoral researcher in research evaluation.

## Structure

```
index.html          Home: about, employment, education
about.html          Redirects to index.html
research.html       Publications, talks, distinctions
projects.html       Library technology projects and guides
projects/           One page per project (images in assets/images/projects/)
contact.html        Contact details
assets/css/style.css  Shared stylesheet
```
## Adding a new project

1. Copy `projects/_template.html`, rename it (e.g. `projects/koha-z3950-setup.html`: lower case, hyphens, no spaces).
2. Replace the words in CAPITALS at the top (title, summary, FILE-NAME, date) and write the content between `CONTENT STARTS` and `CONTENT ENDS`.
3. Put any images in `assets/images/projects/FILE-NAME/`.
4. In `projects.html`, copy an existing `<article class="archive__item project">` block, put the new one on top, and change the link, title and summary.
5. Add the page to `sitemap.xml`.
6. Commit. The comments section works on the new page automatically.

## Last updated

December 2026
