# wrightdk.github.io

My personal site, built with [Hugo](https://gohugo.io) and published by GitHub Pages.

## Adding things

Every `.md` file you add becomes a page and shows up on the homepage. Push to `main` and the site rebuilds itself in about a minute.

**A new project:** add a file to `content/projects/`, e.g. `content/projects/england-1100.md`:

```markdown
---
title: "England 1100"
date: 2027-01-15
status: "In progress"
description: "One or two sentences that show on the homepage."
link: "https://example.com"   # optional: adds an "Open the project" button
---

The project page itself, in normal Markdown.
```

**A new piece of writing:** add a file to `content/writing/`, e.g. `content/writing/first-post.md`:

```markdown
---
title: "First post"
date: 2027-01-20
description: "One line for the homepage."
---

Text of the post.
```

**A project that lives somewhere else** (its own site or repo): give it a `link`, leave the text below the front matter empty, and add `build:` / `  render: never` to the front matter. Its homepage entry then goes straight to the link (shown with ↗) and no page is made for it. See `content/projects/repertory.md`.

The "Writing" section only appears on the homepage once there's at least one post in it. Add `draft: true` to the top of a file to keep it off the live site.

You can do all of this in the browser: on GitHub, open the folder, click **Add file → Create new file**, paste, and commit.

## Writing in the browser (Pages CMS)

Go to https://app.pagescms.org, sign in with GitHub and open this repo. Writing and Projects show up as two lists; images you upload are saved to `static/images`. Saving commits to GitHub and the site rebuilds in about a minute. The setup lives in `.pages.yml`.

## Changing your name or links

Edit `hugo.toml`. Leave a link as `""` to hide it.

## Previewing on your own computer (optional)

Install Hugo, then run `hugo server` in this folder and open http://localhost:1313.

## Where things live

- `layouts/index.html`: the homepage
- `layouts/_default/single.html`: project and post pages
- `layouts/partials/hero.html`: the cathedral header
- `static/style.css`: all the styling
- `.github/workflows/hugo.yml`: builds and publishes the site on every push
