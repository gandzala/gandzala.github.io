# CLAUDE.md

Personal tech blog of Jozef Gandžala, published at https://gandzala.github.io/.
Topics: programming and architecture, mostly Camunda 8, Java/Spring Boot, Kafka, Kubernetes, IBM BAW.

## Stack

- Hugo (extended, version pinned in `.github/workflows/hugo.yaml`) with the PaperMod theme as a git submodule in `themes/PaperMod`.
- Site config in `hugo.yaml`; extra config in `config/_default/` (merged by Hugo).
- Deployed by GitHub Actions to GitHub Pages on every push to `main`. There is no staging; a push to `main` is publishing.
- Comments: giscus (GitHub Discussions), `layouts/_partials/comments.html`.

## Commands

Run from the repository root (never from `content/` or a subfolder, or Hugo writes a stray `public/` there).

- `hugo server -D` – local preview including drafts, http://localhost:1313/
- `hugo build --gc --minify` – production build into `public/` (ignored by git)
- `hugo new content posts/<slug>/index.md` – new post from `archetypes/default.md`
- `git submodule update --init --recursive` – after a fresh clone

## Layout

- `content/posts/<slug>/index.md` – each post is a page bundle; images and diagram sources live next to `index.md`.
- `content/posts/<slug>/parts/NN-<section>.md` – optional: a long post can split its body into parts, one per `##` section, without front matter.
  `index.md` then contains only `{{% parts %}}` (`layouts/_shortcodes/parts.html`), which merges them in file-name order.
  Use `%`, not `<`, so part headings appear in the table of contents; shortcodes such as `figure` work inside parts.
- `content/cv/` – CV page. `index.md` is plain Markdown copied from the separate `resume` repo; do not edit it here. Its front matter comes from `config/_default/cascade.yaml`. The PDF in the bundle is linked by `layouts/_partials/extend_post_content.html`.
- `layouts/_partials/` – overrides of PaperMod partials. Never edit files under `themes/PaperMod`; override in `layouts/` instead.
- `assets/css/extended/` – custom CSS (PaperMod picks it up automatically).

## Post conventions

Front matter:

```yaml
---
date: '2026-10-16T15:41:00+02:00'   # Europe/Prague
draft: true                          # set to false only when publishing
title: 'Title in Title Case'
summary: 'One or two sentences shown in the post list.'
cover:
  image: 'cover.png'
  relative: true
tags: [...]                          # reuse existing tags where possible
---
```

- Slug: lowercase, hyphenated, descriptive (`request-reply-over-async-messaging-with-camunda`).
- Images via the figure shortcode with alt text:
  `{{< figure src="diagram.png" alt="..." width="317" align="center" >}}`
- Keep the editable source next to every generated image: `.bpmn` for Camunda models, `.puml` for PlantUML. Same base name as the PNG.
- Code blocks always with a language tag (`java`, `yaml`, `bash`, …).
- Link to official docs (docs.camunda.io etc.) the first time a product or concept appears.
- State versions the article was tested on (e.g. "Camunda 8.10").

## Writing style

- English, first person singular, direct and practical. Explain *why* before *how*.
- One sentence (or clause) per line in Markdown source, so diffs and review comments stay line-precise. Don't reflow paragraphs.
- Short paragraphs, `##` for sections, `###` sparingly. No `#` heading in the body (the title is in front matter).
- No marketing language, no filler intros or "In conclusion" summaries, no emoji in prose.
- Support abstract descriptions with concrete examples and real failure modes.

## Scaffolding a new post

When asked to scaffold or set up a new post, create structure only.

1. Don't research the topic, read docs, or draft content. Create only a generic structure for a post.
2. From the repository root: `hugo new content posts/<slug>/index.md` (uses `archetypes/posts.md`).
   Set the title; leave `summary: 'TODO'` and `tags: ['TODO']`.
   Keep the generated time, written with the Europe/Prague offset; never put a future date, because Hugo silently skips such posts, even with `-D`.
3. Body: only the top-level `##` headings, taken from the author's outline.
   If none was given, propose 4–6 headings from the request alone and confirm them.
   No `###` headings, no TODO notes, no prose, no code, no images.
   With `parts/`: one file per heading (`parts/01-<heading-slug>.md`), and `{{% parts %}}` in `index.md`.
4. Check `hugo build -D` adds no errors or warnings and the post appears in `public/posts/<slug>/`.
5. Don't commit unless asked; then use `Draft: <title>`.

## Workflow

- Each part file starts with a stage comment: `<!-- Stage: Outlining|Drafting|Revising|Proofreading -->`.
  To review a post stage by stage, use the `review-post` skill (`.claude/skills/review-post/SKILL.md`).
- New posts start as `draft: true`. Commit drafts with the message prefix `Draft: <title>`.
- Posts are reviewed by friends before publishing; don't flip `draft` to `false` or push to `main` unless asked.
- When editing an existing post, change only what was asked. Preserve the author's wording and line breaks; suggest larger rewrites instead of applying them.
- Before declaring a post done: `hugo build` has no errors or warnings, all figures resolve, links work, front matter is complete. Tags and cover are added.
- Commit messages: short, imperative, English (`Add summary to the post.`).

## Don'ts

- Don't commit `public/`, `resources/_gen/`, `.hugo_build.lock`, `.DS_Store`, `.idea/`.
- Don't touch `themes/PaperMod` (submodule) or the giscus IDs in `comments.html`.
- Don't change `baseURL` or the deploy workflow without being asked.
