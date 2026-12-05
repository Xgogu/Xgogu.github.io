# Yonghang Chen - Academic Website

English academic homepage based on AcademicPages, prepared for GitHub Pages at https://xgogu.github.io.

## Content

- `_pages/about.md`: biography and homepage sections.
- `_data/research.json`: research projects shared by the homepage and CV.
- `_data/papers.json`: publications with explicit publication status.
- `_data/experience.json`: research experience shared by the homepage and CV.
- `_includes/flashrt.html`: FlashRT Contributor entry shared across pages.
- `_pages/cv.md`: redirect from legacy CV routes to the supplied PDF.
- `files/Yonghang_Chen_CV.pdf`: the original user-supplied CV, unchanged.
- `assets/css/profile.css`: typography and responsive layout with dark-theme support.
- `_config.yml`: site metadata, links, and exclusions for upstream demo content.

Research claims and statuses follow the supplied CV. FlashRT is listed as Contributor without assigning unprovided implementation details. The original homepage's bachelor's institution and Google Scholar link are retained. Author lists are shown only when supplied in the CV; unprovided paper URLs are omitted.

## Local development

With Ruby and Bundler installed:

```sh
bundle install
bundle exec jekyll serve --host 127.0.0.1
```

For a production build:

```sh
bundle exec jekyll build
```

## Publishing

This checkout retains its original GitHub remote. Review the changes and push to the branch configured in GitHub Pages when ready. Local changes do not update the public website until pushed and built.

AcademicPages and Minimal Mistakes attribution remains in the footer.
