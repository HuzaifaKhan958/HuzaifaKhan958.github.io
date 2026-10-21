# Mohammad Huzaifa Ahmed Khan · Portfolio

Personal academic portfolio for master's scholarship applications. Plain HTML and CSS, no build step, no tracking.

Live site (after publishing): https://huzaifakhan958.github.io/

## Publish on GitHub Pages

1. On GitHub, create a new **public** repository named exactly `HuzaifaKhan958.github.io`.
2. Click **Add file → Upload files**, drag in everything from this folder (`index.html`, `README.md`, `.nojekyll` and the `assets` folder), then **Commit changes**.
3. Open **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute or two the site is live at https://huzaifakhan958.github.io/

If you would rather keep the portfolio in a repository with a different name (for example `portfolio`), the steps are the same and the address becomes `https://huzaifakhan958.github.io/portfolio/`.

## Folder layout

```
index.html                 the whole page: content, styles and a small script
assets/img/                photos, diagrams and project figures
assets/proof/              certificates and letters shown in the "View" pop-up
assets/docs/               CV and research proposal (PDF)
```

## Common edits

- **Change text:** open `index.html` and search for the sentence you want to change. Each section starts with a `<section id="...">` tag: `about`, `research`, `experience`, `projects`, `publications`, `teaching`, `education`, `certificates`, `contact`.
- **Add a certificate or letter:** save it as a JPG in `assets/proof/`, then copy any existing `<li class="cert">` row in the certificates section and change the title, issuer, date and file name.
- **Replace the CV:** overwrite `assets/docs/Huzaifa-Khan-CV.pdf` with the new file (keep the same name). Every "CV (PDF)" button on the page then opens the new version. The page text itself (Quick read, Experience, Education) does not read the PDF, so if a job title, date or bullet changes, edit the matching words in `index.html` too.
- **Replace the research proposal:** export the Word file as PDF and overwrite `assets/docs/Huzaifa-Khan-Research-Proposal.pdf` (keep the same name).
- **Replace the photo:** overwrite `assets/img/huzaifa.jpg` (portrait, about 4:5).
