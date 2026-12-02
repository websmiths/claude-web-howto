# Website notes

A small static site of case studies about building websites with Claude Code.
Plain HTML and one CSS file. No build step.

## Files

| File | What it is |
|---|---|
| `index.html` | Home page. Lists the case studies. |
| `toolkit.html` | What to know first: Terminal, Git, GitHub, DNS, hosting, forms, secrets. Shared by every case study. |
| `cases/portfolio-site.html` | Case study 1: the portfolio site for Soren Carlbergg. |
| `cases/teaching-site.html` | Case study 2: how this site was built. |
| `cases/_template.html` | Copy this to start a new case study. |
| `assets/site.css` | All the styles. The colours are at the top. |
| `assets/img/` | Screenshots (WebP, 1200 px wide) and one 640 × 400 thumbnail per case study for the home page. |
| `mockups/` | The four style mock-ups from the start. Not linked from the site. |

## Preview

Open `index.html` in a browser, or run a small local server:

```bash
npx serve . -l 4323
```

Then go to http://localhost:4323

## Add a case study

1. Copy `cases/_template.html` to `cases/<short-name>.html`.
2. Replace every word in CAPITALS.
3. Copy the `<article class="step">` block once per step, and add a matching item to the route list at the top. Set `--n` to the number of steps.
4. Add screenshots to `assets/img/<case>/`, and a 640 × 400 thumbnail as `assets/img/thumb-<case>.webp`. Use `<figure class="shot">` in the page. Strip photo metadata (camera, GPS) before you add a phone photo.
5. In `index.html`, copy the case `<li>` for case study 01, change the number, title, text and link, and remove the "Next case study" placeholder or move it down.
6. If the case needs new background knowledge, add a section to `toolkit.html` and link to it.

Or ask Claude: "Add case study 2 about <project>. Follow `cases/_template.html` and the style of case study 1. The transcript is at <path>."

## Privacy

Before you publish, search for private details. Nothing on this site should include a client's email, phone number or address, any access keys, or personal details about us.

```bash
grep -rniE "@[a-z0-9-]+\.|gmail|hotmail|\+61" --include="*.html" .
```
