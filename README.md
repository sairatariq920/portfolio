# Saira Tariq Portfolio

An animated one-page portfolio for a graphic designer, styled like a printed folio: red marker titles, a polaroid About section, a table of contents, chapter pages, case studies, a CV and a contact page. Plain HTML, CSS and JavaScript in one file: no build step.

## Open it
- In the VS Code terminal run `node serve.js`, then open http://localhost:5500 in your browser.
- Or install the "Live Server" extension, right-click `index.html` → **Open with Live Server**.
- Don't preview it through a tool that loads only the HTML file: images in `work/` load only when the page is opened from this folder.

## Make it yours
Everything you need to change is at the top of the `<script>` in `index.html`:

- `ME`: your name, email, what you do, languages, tools, the words in the red scrolling band, and `social` profile links (the row is hidden while the list is empty), e.g. `["Behance","https://www.behance.net/your-name"]`.
- `CHAPTERS`: the work chapters, in order. `cat` links a chapter to its projects. `look:"logo"` shows square white tiles; `look:"board"` shows images at their original proportions. `more` adds the Instagram callout.
- `WORK`: your projects. Each one has:
  - `t` title, `cat` chapter, `y` year (optional)
  - `img` image, e.g. `"work/my-poster.jpg"`
  - `client`, `role`, `d` description (shown in the case study)
  - `r` width/height ratio for board chapters, e.g. `1536/1024`
  - `bg` background colour behind the image (optional)
  - `gallery` extra images for the case study (optional)
- `JOBS` and `EDU`: work experience and education.

Put your images in the `work/` folder. JPG, PNG or WebP, around 1600px wide, works well.

`index-overprint-version.html` is a backup of the earlier design.
