# Hoang Dong Nghi Nguyen — CV website

A responsive static CV and portfolio site for healthcare and pharmaceutical data
analytics. The site uses plain HTML, CSS, and JavaScript and has no build step or
runtime dependencies.

## Local preview

With Node.js and npm installed, run this from the repository root:

```powershell
npx --yes serve .
```

Open the local URL printed by the command. The CV is also available directly at
`assets/CV_NGHI.pdf`.

## Project structure

```text
index.html                         CV content and portfolio links
styles.css                         Responsive, print-friendly styles
script.js                          Mobile navigation and keyboard behavior
assets/CV_NGHI.pdf                 Downloadable CV
doc/CV_NGHI.pdf                    Preserved source CV
.github/workflows/deploy-pages.yml GitHub Pages deployment
```

The two PDF files are copies of the supplied CV. Update both when replacing the
source CV; the download button points to `assets/CV_NGHI.pdf`. Edit the profile,
experience, project links, and motivation letter directly in `index.html`.

## GitHub Pages deployment

The `Deploy static site to GitHub Pages` workflow deploys the repository root
when changes are pushed to `main`. It can also be started manually from the
**Actions** tab. No build step is required.

For a repository-level Pages site:

1. Open **Settings → Pages** on GitHub.
2. Set **Build and deployment → Source** to **GitHub Actions**.
3. Push changes to `main` and monitor the deployment workflow in **Actions**.

The expected site URL is
<https://mr-eggman.github.io/Nguyenhoangdongnghi/>.

## Content and customization notes

- CV details and the downloadable PDF are based on the supplied
  `Hoang_Dong_Nghi_Nguyen_CV_Data_Analyst.pdf`.
- The motivation section uses the text provided for the website, with the
  school name styled consistently as emlyon business school.
- Portfolio and publication links are supplied directly in `index.html`.
- The site uses system fonts and does not load external font services.
