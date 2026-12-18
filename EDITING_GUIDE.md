# How to change your website

Your site (https://baksho.github.io) is built from plain text files in the repository `baksho/baksho.github.io`. Almost every change means editing one file, committing it and pushing. This guide lists where each piece of content lives and the exact format to use.

Everything below was checked against the files in your repository as of 18 December 2026. Where I have not verified something, it says so.

## 1. The basic workflow

1. Open the file in the repository folder on your computer (any text editor works, for example VS Code or Notepad).
2. Make the change and save.
3. Open **GitHub Desktop**, check the changed files, write a short commit message, **Commit**, then **Push origin**.
4. Wait one to two minutes while GitHub Actions rebuilds the site. The Actions tab on GitHub shows progress.
5. Open the page and press **Ctrl+F5** (hard refresh).

> **Why Ctrl+F5?** The stylesheet link on your site (`main.css?v=...`) has a version value that never changes, so a browser may keep showing an old stylesheet. A hard refresh fixes it. This only affects design changes, not text changes.

### Before every commit

The "Prettier Code Formatter" GitHub Action fails if a file is not formatted. It does not break the site, but it shows a red cross. To avoid it, run this in the repository folder before committing:

```bash
npx prettier . --write
```

(The first time you may need `npm install --save-dev prettier @shopify/prettier-plugin-liquid`.)

### Writing rules that apply to all the data files (`.yml`)

- Indent with **2 spaces**, never tabs.
- Every list item starts with `- `.
- Put **quotes** around any text that contains a colon (`:`) followed by a space, or starts with a special character. Example: `title: "My: Cool Site"`.
- A dollar sign (`$`) is fine in the CV text.
- Text fields on the CV page accept Markdown: `**bold**`, `*italics*`, `[link text](https://example.com)`.
- Text containing a backslash needs it doubled inside quotes (the CV publication list uses `\\*` for an asterisk).

## 2. Quick reference: what lives where

| What you want to change                                                         | File or folder                                                                        |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| News on the About page and on `/news/`                                          | one file per item in `_news/`                                                         |
| Hero text (first screen) and bio paragraphs of the About page                   | top and body of `_pages/about.md`                                                     |
| How many news items / blog posts the About page shows                           | `announcements: limit:` and `latest_posts: limit:` in `_pages/about.md`               |
| CV page: interests, education, research, publications, industry, skills, awards | `_data/cv_page.yml`                                                                   |
| The downloadable CV PDF                                                         | replace `assets/pdf/Suvinava_Basak_CV.pdf` (keep the same file name)                  |
| Publications page, and "selected" papers on the About page                      | `_bibliography/papers.bib`                                                            |
| Projects page                                                                   | one file per project in `_projects/`                                                  |
| Research Notes (papers, summaries, detailed notes)                              | `_data/papers.yml`, `_data/paper_categories.yml`, `_includes/notes/`, `_pages/notes/` |
| Books                                                                           | `_data/books.yml`                                                                     |
| Infographics                                                                    | `_data/infographics.yml` and `assets/infographics/`                                   |
| Playgrounds                                                                     | `_data/playgrounds.yml`, `_pages/playgrounds/`, `assets/playgrounds/`                 |
| Blog posts                                                                      | one file per post in `_posts/`                                                        |
| Teaching                                                                        | one file per course in `_teachings/`                                                  |
| Email, GitHub, LinkedIn, ORCID, Google Scholar, Medium links                    | `_data/socials.yml`                                                                   |
| Impressum and privacy page details                                              | `_data/legal.yml`                                                                     |

Note: `_data/cv.yml` is **not** used by the CV page any more. The comment at the top of `cv_page.yml` says it is only used by the "Render a CV" GitHub Action.

## 3. News on the About page

Add a new file in `_news/`. The file name is free, but a date-first name keeps the folder tidy, for example `_news/2026-12-18-my-news.md`. Copy this format (it matches your existing news files):

```markdown
---
layout: post
date: 2026-12-18
inline: true
related_posts: false
---

Your news text here. Markdown works, for example _italics_ and [links](https://example.com).
```

- The `date:` line decides the order. Newest comes first.
- The About page shows the newest 5 items (`limit: 5` in `_pages/about.md`). All items are on `/news/`.
- To change a news item, edit its file. To remove one, delete its file.

## 4. The CV page (`_data/cv_page.yml`)

The CV page is generated from this one file. The sections appear in a fixed order: Research Interests, Education, Research Experience, Publications, Industry Experience, Technical Skills, Awards & Recognition. The sidebar on the left is built from those section headings.

> Adding a completely **new section** (for example "Teaching" on the CV) is a layout change, not a data change. Ask me and I will give you the changed files.

### 4.1 Research interests

A single paragraph:

```yaml
interests: My research interests lie at the intersection of ...
```

### 4.2 Education, research and industry entries

The three lists `education:`, `research:` and `industry:` use the same fields. Copy an existing entry to add a new one.

```yaml
- start: Oct 2023 # free text, e.g. "Oct 2023"
  end: Mar 2018 # leave this line out and the page shows "Ongoing"
  location: Braunschweig, Germany
  title: Master of Science (M.Sc.) in Data Science
  org: Technische Universität Braunschweig, Germany
  lines: # optional: short lines under the organisation
    - "**Thesis**: End-to-End Calibration: ..."
    - "**Thesis advisor**: [Prof. Dr. Nicole Mücke](https://scholar.google.com/...)"
  items: # optional: bullet points (used for research and industry entries)
    - "Collaborated on developing an ML pipeline ..."
  links: # optional: small outlined buttons below the entry
    - label: Thesis Report
      url: https://github.com/...
```

**To change a date:** edit `start:` or `end:` of that entry. Dates are free text, so write them the way you want them to appear.

**Order:** entries appear in the order they are written, so put the newest first.

### 4.3 Publications

```yaml
publications:
  - text: "S. Basak, “*Title in italics*”, 2026. Oral presentation at ..."
    links:
      - label: Paper
        url: https://arxiv.org/abs/...
      - label: Presentation
        url: https://drive.google.com/...
```

Remember to double the backslash for an asterisk (`\\*` for "equal contribution").

### 4.4 Skills (to add a skill)

Each skill group has a `name` and an `items` line. Items are separated by `•` (space, bullet, space).

**Add a skill to an existing group:** edit that group's `items:` text.

```yaml
- name: Programming
  items: Python • Julia • SQL • MATLAB • Rust
```

**Add a new group:**

```yaml
- name: Cloud
  items: AWS • GCP
```

### 4.5 Awards

```yaml
awards:
  - title: Deutschlandstipendium (2025/26)
    text: Merit-based scholarship for high-achieving and committed students.
```

### 4.6 The CV PDF

The PDF icon at the top right of the CV page points to `assets/pdf/Suvinava_Basak_CV.pdf`. To update it, replace that file with the new PDF and keep the same file name. (The path is set by `cv_pdf:` in `_pages/cv.md` and in `_data/socials.yml`.)

## 5. The About page text (`_pages/about.md`)

- The first screen: the `hero:` block at the top (`eyebrow`, `role`, `bio`).
- The subtitle under the name: `subtitle:`.
- The paragraphs below the front matter (after the second `---`) are the bio text. They are normal Markdown.
- The small line under the profile photo: `more_info:`. The photo is `assets/img/prof_pic.jpg`.
- Selected papers on the About page come from `_bibliography/papers.bib` (see section 6).

## 6. Publications (`_bibliography/papers.bib`)

Add new papers **at the top** of the file. Each entry becomes a card on `/publications/`. Copy an existing entry, for example:

```bibtex
@inproceedings{younis2026literature,
  abbr        = {ICDM},
  bibtex_show = {true},
  title       = {Title of the paper},
  author      = {Younis, Raneen and Basak, Suvinava},
  booktitle   = {IEEE ICDM 2026, Demo Track},
  year        = {2026},
  note        = {Accepted. To appear in ...},
  arxiv       = {2603.00612},
  preview     = {icdm-codhy.webp},
  abstract    = {...},
  selected    = {true}
}
```

- `selected = {true}` also shows the paper on the About page.
- Optional fields listed in the file's own header comment: `abstract`, `pdf` (a file in `assets/pdf/`), `code` (GitHub URL), `html` (project page), `slides`, `poster`, `preview` (an image in `assets/img/publication_preview/`), `award`, `doi`.
- In BibTeX, protect capital letters with braces (`{A}n {AI}`) and write German umlauts as `{\"u}`.

> The CV page has its own publication list in `_data/cv_page.yml`. Update both places when you add a paper.

## 7. Projects (`_projects/`)

Each project is one Markdown file, for example `_projects/2_codhy.md`. The top part (between the `---` lines) holds the card details, the rest is the text shown in the details pop-up.

```markdown
---
layout: page
title: "Project title"
kicker: Student research assistant # small line above the title
subtitle: "Group, institute, advisors."
area: Biomedical AI, LLMs, Knowledge Graphs # shown as "Research area"
description: One or two sentences for the card.
group: selected # selected or additional (the two groups used today)
importance: 2 # a number; it appears to control the order, so check after adding
thumb: /assets/img/publication_preview/icdm-codhy.webp
icon: fa-flask # a Font Awesome icon name
github: https://github.com/baksho/CoDHy
paper: https://arxiv.org/abs/2603.00612
links:
  - label: Repository
    url: https://github.com/baksho/CoDHy
  - label: Paper
    url: https://arxiv.org/pdf/2603.00612
stack: LLMs, RAG, Knowledge Graphs, Multi-Agent Systems, Python # becomes the tech-stack chips
---

### Research motivation

Text in Markdown ...

### Objectives

- Point one
- Point two
```

The easiest way to add a project is to **copy an existing project file**, rename it (for example `13_my_project.md`) and change the content.

## 8. Research Notes

Each paper on `/notes/` needs **four things with the same `id`**:

1. an entry in `_data/papers.yml`
2. `_includes/notes/<id>-summary.html` (the quick summary shown in the pop-up)
3. `_includes/notes/<id>-note.html` (the detailed note)
4. `_pages/notes/<id>.md` (the page for the detailed note)

### 8.1 The entry in `_data/papers.yml`

```yaml
- id: uq-survey
  title: A Survey on Uncertainty Quantification Methods for Deep Learning
  authors: Wenchong He, Zhe Jiang, and colleagues
  venue: ACM Computing Surveys 2026
  doi: https://doi.org/10.1145/3786319
  link_label: Paper # optional: label for the link when there is no DOI (default: DOI)
  cover: uq-survey.png # optional: screenshot of the first page, file in assets/img/notes/
  category: trustworthy-ml # must match an id in _data/paper_categories.yml
  glyph: "∿  σ  ◌" # three symbols drawn on the typographic cover (used when there is no cover image)
  takeaway: One to three sentences.
  interpretation: One sentence.
```

### 8.2 The page file `_pages/notes/<id>.md`

```markdown
---
layout: note
paper: uq-survey
title: "A Survey on Uncertainty Quantification Methods for Deep Learning"
permalink: /notes/uq-survey/
nav: false
---
```

### 8.3 The two HTML files

Copy an existing pair (for example `calibration-summary.html` and `calibration-note.html`) and replace the text. Keep the heading structure (`<h2>`, `<h3>`) and the **Personal perspective** heading exactly as in the existing notes. That heading carries the class `sb-note-persp`, which makes it blue. Math is written with `\( ... \)` for inline and `\[ ... \]` for display equations.

### 8.4 Categories (`_data/paper_categories.yml`)

Add a category here first if a paper belongs to a new one. Sections appear in this order.

```yaml
- id: trustworthy-ml
  title: Trustworthy ML
  description: Calibration, uncertainty quantification, robustness, and interpretability.
```

### 8.5 Paper thumbnails

If a paper has no `cover:` image, a typographic cover with the title and glyph symbols is drawn automatically. To use a screenshot of the first page instead, put the image in `assets/img/notes/` and add `cover: <file name>` to the paper's entry.

## 9. Books (`_data/books.yml`)

```yaml
- title: "Deep Learning for the Life Sciences"
  author: "Bharath Ramsundar, Peter Eastman, Patrick Walters, Vijay Pande"
  category: academic # academic or novels (two shelves)
  cover: deep-learning-for-the-life-sciences.webp # file in assets/img/books/
  status: ongoing # ongoing = "Ongoing" badge, planned = "Planned" badge, leave out = finished
```

If a book has no cover, a typographic cover is drawn automatically. Books appear in the order of the file.

## 10. Infographics (`_data/infographics.yml`)

```yaml
- slug: backpropagation
  title: "Backpropagation"
```

For each `slug` the following files must exist:

- `assets/infographics/<slug>-1x.png`
- `assets/infographics/<slug>-2x.png`
- `assets/infographics/<slug>.pdf`
- `assets/img/infographics/<slug>.webp` (thumbnail)

The order in the file is the order on the page.

## 11. Playgrounds

**Entry in `_data/playgrounds.yml`:**

```yaml
- slug: attention-visualizer
  group: "Foundations" # starts a new heading on the page when it changes
  title: "Attention Visualizer"
  description: "One sentence under the title."
```

**Page file `_pages/playgrounds/<slug>.md`:**

```markdown
---
layout: playground
app: attention-visualizer
title: "Attention Visualizer"
permalink: /playgrounds/attention-visualizer/
nav: false
---
```

**Other files:** the app itself is `assets/playgrounds/<slug>.html`, and the thumbnails are `assets/img/playgrounds/<slug>-light.webp` and `<slug>-dark.webp`.

## 12. Blog posts (`_posts/`)

File name: `YYYY-MM-DD-title-with-dashes.md`. Your current posts link to Medium, so the front matter looks like this:

```markdown
---
layout: post
title: "Post title"
date: 2026-03-06 # used for ordering
hide_date: false
description: "The opening paragraph shown on the card."
external_source: Medium
tags: deep-learning math
related_posts: false
redirect: https://medium.com/@basak.suvinava2008/your-post-link
thumbnail: /assets/img/posts/your-image.webp
---
```

Some of your existing post files still have `TODO` comments in their front matter (title, real publication date, opening paragraph). Those are reminders to check the values, not errors.

## 13. Teaching (`_teachings/`)

One file per course, for example `_teachings/mathematical-algorithms-and-programming-2.md`:

```markdown
---
layout: course
title: Mathematical Algorithms and Programming 2
role: Teaching assistant (Student Hilfswissenschaftler)
institution: Institut für Analysis und Algebra, TU Braunschweig
level: Bachelor # Bachelor or Master
description: Led tutorials and graded assignments.
year: 2025
term: Summer semester 2025
location: TU Braunschweig, Germany
course_id: mathematical-algorithms-and-programming-2
---
```

Courses are grouped by `year`, newest year first.

## 14. Links, contact details and legal pages

- **`_data/socials.yml`:** `email`, `github_username`, `linkedin_username`, `orcid_id`, `scholar_userid`, `medium_url`, `cv_pdf`. Change a value there and every place that uses it updates (the About page icons, the search palette and the page metadata).
- **`_data/legal.yml`:** the details used by the Impressum (`/impressum/`) and the privacy page. The file's own comments say to replace every `[bracketed]` placeholder, and that a German Impressum needs a postal address at which you can be served (no P.O. box). I have not checked the legal requirements myself, so please verify what your Impressum must contain.

## 15. Images

- Use **`.webp`** for thumbnails and covers (small files, fast loading). Your existing images follow this.
- Keep the same naming pattern as the existing files in each folder.
- Folders: `assets/img/books/`, `assets/img/notes/`, `assets/img/posts/`, `assets/img/publication_preview/`, `assets/img/infographics/`, `assets/img/playgrounds/`, `assets/img/prof_pic.jpg`.

## 16. Where the design (colours, spacing, layout) lives

You usually do not need to touch these. If you want a design change, send me the request and I will return only the changed files.

| File                                                         | Controls                                                                                     |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| `_sass/_stage.scss`                                          | Loss-landscape background, subpage positions and widths                                      |
| `_sass/_site-pages.scss`                                     | Research Notes, Projects, Books, Infographics, Playgrounds, the "Please note" box and modals |
| `_sass/_cv.scss`                                             | The CV page                                                                                  |
| `_sass/_portfolio.scss`                                      | Top navigation bar and the About page                                                        |
| `_layouts/` (`default.liquid`, `cv-page.liquid`, and others) | Page structure                                                                               |

## 17. If something goes wrong

- **A red cross on GitHub:** open the failed run in the **Actions** tab. A "Prettier" failure is only formatting (run `npx prettier . --write`, commit, push). A build failure usually means a typo in a `.yml` file, most often the indentation or a missing quote.
- **The change does not show up:** wait two minutes, then press Ctrl+F5.
- **A page looks broken after editing a data file:** undo your last edit in GitHub Desktop (right-click the commit, **Revert**) and compare it with an existing entry.
- **You are not sure about a format:** copy an existing entry in the same file and change its values. That is the safest way.

If you prefer not to edit files by hand, send me the change you want and I will return the updated files as a zip.
