/* ============================================================
   Devanath P R — personal academic site
   Layout modelled on the AcademicPages / Minimal Mistakes theme:
   top masthead, sticky author sidebar, clean sans-serif body.
   ============================================================ */

:root {
  --text: #494e52;
  --text-strong: #222831;
  --muted: #7a8288;
  --link: #2f7f93;
  --link-hover: #1d5a69;
  --border: #f2f3f3;
  --border-strong: #e1e4e6;
  --bg: #ffffff;
  --bg-soft: #f8f9f9;
  --footer-bg: #f2f3f3;

  --sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue",
          "Lucida Grande", Arial, sans-serif;
  --serif: Georgia, "Times New Roman", Times, serif;

  --max-w: 1180px;
  --sidebar-w: 230px;
}

* { box-sizing: border-box; }

html { font-size: 16px; scroll-behavior: smooth; }
@media (min-width: 1024px) { html { font-size: 17px; } }

@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
}

body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font-family: var(--sans);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
  overflow-wrap: break-word;
}

img { max-width: 100%; display: block; }

a { color: var(--link); text-decoration: none; }
a:hover { color: var(--link-hover); text-decoration: underline; }
a:focus-visible, button:focus-visible {
  outline: 2px solid var(--link);
  outline-offset: 2px;
}

/* ---------- masthead ---------- */

.masthead {
  position: sticky;
  top: 0;
  z-index: 20;
  background: var(--bg);
  border-bottom: 1px solid var(--border-strong);
}

.masthead__inner {
  max-width: var(--max-w);
  margin: 0 auto;
  padding: 14px 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
}

.site-title {
  font-weight: 700;
  font-size: 1.1rem;
  color: var(--text-strong);
}
.site-title:hover { color: var(--text-strong); text-decoration: none; }

.masthead nav ul {
  display: flex;
  flex-wrap: wrap;
  gap: 4px 22px;
  list-style: none;
  margin: 0;
  padding: 0;
  font-size: 0.95rem;
}

.masthead nav a {
  color: var(--text);
  padding: 4px 0;
  border-bottom: 2px solid transparent;
}
.masthead nav a:hover { text-decoration: none; color: var(--text-strong); border-bottom-color: var(--muted); }
.masthead nav a[aria-current="page"] { color: var(--text-strong); border-bottom-color: var(--link); }

/* ---------- page layout ---------- */

.layout {
  max-width: var(--max-w);
  margin: 0 auto;
  padding: 2.25em 24px 3em;
  display: grid;
  grid-template-columns: var(--sidebar-w) minmax(0, 1fr);
  gap: 3em;
}

@media (max-width: 860px) {
  .layout { grid-template-columns: 1fr; gap: 1.5em; padding-top: 1.5em; }
}

/* ---------- author sidebar ---------- */

.sidebar { font-size: 0.85rem; }

@media (min-width: 861px) {
  .sidebar { position: sticky; top: 80px; align-self: start; }
}

.author__avatar img {
  width: 100%;
  max-width: 175px;
  height: auto;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  object-position: center top;
  border-radius: 50%;
  border: 1px solid var(--border-strong);
  padding: 4px;
  background: var(--bg);
}

.author__name {
  margin: 0.9em 0 0.2em;
  font-size: 1.3rem;
  font-weight: 700;
  color: var(--text-strong);
  line-height: 1.25;
}

.author__bio {
  margin: 0 0 1em;
  color: var(--muted);
  font-size: 0.9rem;
}

.author__urls {
  list-style: none;
  margin: 0;
  padding: 0;
}
.author__urls li { margin: 0 0 0.55em; display: flex; align-items: baseline; gap: 0.6em; }
.author__urls i { width: 1.1em; text-align: center; color: var(--text); flex-shrink: 0; }
.author__urls a { color: var(--text); }
.author__urls a:hover { color: var(--link); }

@media (max-width: 860px) {
  .sidebar {
    display: grid;
    grid-template-columns: 96px 1fr;
    gap: 0 1.2em;
    align-items: center;
    padding-bottom: 1.2em;
    border-bottom: 1px solid var(--border-strong);
  }
  .author__avatar img { max-width: 96px; }
  .author__name { margin-top: 0; }
  .author__urls {
    grid-column: 1 / -1;
    display: flex;
    flex-wrap: wrap;
    gap: 0.2em 1.2em;
    margin-top: 0.8em;
  }
  .author__urls li { margin: 0; }
}

/* ---------- main content ---------- */

.page__title {
  margin: 0 0 0.6em;
  font-size: 1.9rem;
  line-height: 1.25;
  font-weight: 700;
  color: var(--text-strong);
}

.page__content h2 {
  margin: 2em 0 0.8em;
  padding-bottom: 0.35em;
  border-bottom: 1px solid var(--border-strong);
  font-size: 1.35rem;
  font-weight: 700;
  color: var(--text-strong);
}
.page__content h2:first-child { margin-top: 0; }

.page__content h3 {
  margin: 0;
  font-size: 1rem;
  font-weight: 600;
  color: var(--text-strong);
  line-height: 1.45;
}

.page__content p { margin: 0 0 1.1em; }

.callout {
  margin: 0 0 1.5em;
  padding: 0.9em 1.1em;
  background: var(--bg-soft);
  border-left: 4px solid var(--link);
  border-radius: 3px;
}
.callout p { margin: 0; }
.callout .label {
  display: block;
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--muted);
  margin-bottom: 0.2em;
}

/* CV-style entries: dates on the left */
.cv-list { margin: 0; padding: 0; list-style: none; }
.cv-entry {
  display: grid;
  grid-template-columns: 9.5em minmax(0, 1fr);
  gap: 1em;
  padding: 0.65em 0;
  border-bottom: 1px solid var(--border);
}
.cv-entry:last-child { border-bottom: none; }
.cv-entry .when { color: var(--muted); font-size: 0.9rem; padding-top: 0.05em; }
.cv-entry .org { margin: 0.1em 0 0; font-size: 0.93rem; color: var(--text); }

@media (max-width: 520px) {
  .cv-entry { grid-template-columns: 1fr; gap: 0.1em; }
}

/* Publications / talks — AcademicPages archive style */
.archive__item {
  padding: 1em 0;
  border-bottom: 1px solid var(--border);
}
.archive__item:last-of-type { border-bottom: none; }
.archive__item h3 { font-size: 1.05rem; }
.archive__item .type {
  display: inline-block;
  margin-bottom: 0.35em;
  padding: 0.05em 0.55em;
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--link);
  background: #eaf4f6;
  border-radius: 3px;
}
.archive__item .type.talk { color: #8a5a00; background: #fbf1df; }
.archive__item .venue { margin: 0.3em 0 0; font-size: 0.93rem; }
.archive__item .meta { margin: 0.2em 0 0; font-size: 0.88rem; color: var(--muted); }

/* Year filter */
.year-filter { display: flex; flex-wrap: wrap; gap: 0.5em; margin: 0 0 0.6em; }
.year-pill {
  font: inherit;
  font-size: 0.82rem;
  padding: 0.25em 0.9em;
  border: 1px solid var(--border-strong);
  border-radius: 999px;
  background: var(--bg);
  color: var(--text);
  cursor: pointer;
}
.year-pill:hover { border-color: var(--link); color: var(--link); }
.year-pill.is-active { background: var(--link); border-color: var(--link); color: #fff; }
.no-results { color: var(--muted); font-style: italic; }

/* Honours */
.honors { list-style: none; margin: 0; padding: 0; }
.honors li { display: grid; grid-template-columns: 4em 1fr; gap: 0.5em; padding: 0.35em 0; }
.honors .year { color: var(--muted); }

/* Buttons */
.btn {
  display: inline-block;
  padding: 0.45em 1.1em;
  font-size: 0.9rem;
  font-weight: 600;
  color: #fff;
  background: var(--link);
  border-radius: 4px;
}
.btn:hover { background: var(--link-hover); color: #fff; text-decoration: none; }

/* Contact */
.contact-list { list-style: none; margin: 0 0 1.5em; padding: 0; }
.contact-list li { display: flex; gap: 0.75em; align-items: baseline; padding: 0.4em 0; border-bottom: 1px solid var(--border); }
.contact-list i { width: 1.2em; text-align: center; }
.contact-list .k { min-width: 8em; font-weight: 600; color: var(--text-strong); }

/* ---------- footer ---------- */

.page__footer {
  background: var(--footer-bg);
  border-top: 1px solid var(--border-strong);
  color: var(--muted);
  font-size: 0.8rem;
}
.page__footer .inner {
  max-width: var(--max-w);
  margin: 0 auto;
  padding: 1.6em 24px;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 0.8em;
}
.page__footer .follow { display: flex; gap: 1.1em; flex-wrap: wrap; }
.page__footer a { color: var(--text); }
.page__footer i { margin-right: 0.3em; }
