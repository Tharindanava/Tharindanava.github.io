# Tharinda Navarathne: personal website

Source for **https://tharindanava.github.io**, built with Jekyll from
[sbryngelson/academic-website-template](https://github.com/sbryngelson/academic-website-template) (MIT).

## Where things live

| What | File |
|---|---|
| Name, title, links, navbar pages | `_config.yml` |
| Home page text | `_pages/home.md` |
| About page (bio, interests, skills) | `_pages/about.md` |
| Education | `_data/pi.yml` |
| Awards | `_data/awards.yml` |
| News (home sidebar, `/allnews.html`) | `_data/news.yml` |
| Publications | `assets/ref.bib` (PDFs in `papers/`) |
| Project list (cards, navbar menu, tab bar) | `_data/projects.yml` |
| Project pages | `_pages/projects/<slug>.md` |
| Project images and videos | `images/projects/<slug>/` |
| Project styles | `_sass/components/_project.scss` |

`Personal_Website_Material/` holds the raw source material. It is ignored by git
(see `.gitignore`): it contains full-size originals, unpublished manuscripts and
personal documents. Only web-ready copies of what the site uses are committed.

## Adding a project

1. Put its images and videos in `images/projects/<slug>/` (keep videos well under 50 MB).
2. Add an entry to `_data/projects.yml` (slug, title, short label, summary, thumbnail, status, tags).
   It then appears on `/projects/`, in the navbar's **Projects** menu and in the tab bar of every project page.
3. Create `_pages/projects/<slug>.md`:

   ```markdown
   ---
   title: "My Project"
   tagline: "One-line pitch."
   layout: project
   slug: my-project
   permalink: /projects/my-project/
   ---

   {% include figure.html src="/images/projects/my-project/fig.png" alt="..." caption="..." %}
   {% include figure.html style="photo" src="/images/projects/my-project/photo.jpg" alt="..." caption="..." %}
   {% include video.html src="/images/projects/my-project/clip.mp4" poster="/images/projects/my-project/clip.jpg" label="..." caption="..." %}
   {% include video.html loop=true src="..." poster="..." label="..." %}   <!-- silent looping clip -->
   {% include compare.html before="..." after="..." before_label="Before" after_label="After" caption="..." %}
   ```

   Stat tiles: `<div class="stat-grid" markdown="0"><div class="stat"><span class="stat-value">42</span><span class="stat-label">things</span></div></div>`

## Publishing a paper

Add a BibTeX entry to `assets/ref.bib`. Use `file = {name.pdf}` (PDF in `papers/`), `doi`, `arxiv`,
`code`, `abstract`, and `selected = {true}` to show it on the home page.
Do not add PDFs of papers that are still under review.

## Preview locally

Needs Ruby 3.2+ and Bundler:

```bash
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

## Deployment

Every push to `main` builds the site with GitHub Actions (`.github/workflows/deploy.yml`)
and deploys it to GitHub Pages. One-time setting: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
`.github/workflows/ci.yml` also builds the site and checks internal links on every push and pull request.
