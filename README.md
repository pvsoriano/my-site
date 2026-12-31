# Paul V. Soriano's site

A [Hugo](https://gohugo.io) site with its own templates: no theme, no JavaScript, no npm.

## Run it

Install the Hugo version named in `.hugo-version`, then start the server with drafts visible:

```bash
hugo server -D
```

Open the address it prints.

## Add things

| To add | Run | Then |
|---|---|---|
| A blog post | `hugo new blog/my-post.md` | Write it, and delete the `draft: true` line |
| A project | `hugo new projects/my-project.md` | Fill in `repo` and `tech`, and delete `draft: true` |

A project with no body text links straight to its repo. Add text and it gets its own page.

To put images in a post, make it a folder: `hugo new blog/my-post/index.md`, with the images beside `index.md`.

The other pages are `content/_index.md` (home), `content/about.md` and `content/resume.md`. When you edit the resume, change its `updated` date too. Menus and social links are in `hugo.toml`.

## Publish

Pull requests build the site, and any Hugo warning fails the build. Pushing to `main` publishes to GitHub Pages.

One-time setup: in the repository's **Settings → Pages**, set **Source** to **GitHub Actions**. For a custom domain, enter it on the same page and re-run the workflow.

## Upgrade Hugo

Change `.hugo-version` in a pull request. If the build passes, merge it.
