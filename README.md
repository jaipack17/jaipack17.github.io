# jaipack17.github.io

Personal website of Jaikaran Singh. Plain HTML and CSS, served by GitHub Pages from the `main` branch.
The previous website is kept on the `old-website` branch.

## Layout
- `index.html`, `style.css`: the homepage (intro, publications, projects, blog list, creative programming work).
- `images/`: photo, thumbnails (`images/projects/`) and the creative-work collage media (`images/demos/`).
- `files/`: CV.
- `tstag/`: the T-STAG project page.
- `blog/`: blog posts, one folder per post.

## Writing a blog post
1. Make a folder `blog/<name>/` with a `post.md` (front matter + Markdown) and its images.
   See the top of `blog/build.py` for the front-matter fields.
2. Run `python3 blog/build.py` (needs `pip install markdown-it-py mdit-py-plugins pygments`).
   It writes `blog/<name>/index.html` and refreshes the Blog list on the homepage.

## Preview
Run `python3 -m http.server` in this folder and open http://localhost:8000.

## Publish
Commit and push to `main`; GitHub Pages updates the site within a minute or two.
`.nojekyll` tells Pages to serve the files as they are.
