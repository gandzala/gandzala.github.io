---
name: review-post
description: Review the blog post the user is working on, file by file, according to each file's writing stage (outlining, drafting, revising, proofreading). Use when he asks to review or check his post, or runs /review-post with an optional post slug.
---

# Review a post by stage

Review the post one file at a time.
What you check depends on the stage written at the top of each file.
The output is a report in the chat.
The only edits allowed are small typo fixes in files at the proofreading stage.

## 1. Find the post

- If a slug was given, use `content/posts/<slug>/`.
- Otherwise use the post with `draft: true` whose files changed most recently.
- Say which post you are reviewing in the first line of the report.

## 2. Collect the files and their stages

- If the post has `parts/`, review each `parts/*.md` in file-name order.
  Otherwise review the body of `index.md` as a single file.
- The first line of each file holds the stage, as an HTML comment:
  `<!-- Stage: Drafting -->`. Also accept `Status:` instead of `Stage:`, in any letter case.
- Valid stages: Outlining, Drafting, Revising, Proofreading.
- If there is a `<!-- Purpose: ... -->` comment, it is the author's intent for that section.
  Judge the section against it.
- If a file has no stage or an unknown one, say so, and run only the shared checks (step 4) on it.
- Read the whole post before writing anything.
  Scope, overlap and flow can only be judged across all files.

## 3. Stage-specific review

### Outlining

The aim is to scope the topic, collect material, and map out the sections.

- Briefly suggest what is missing from the scope or what should be removed.
- Look for: overlap between sections, gaps a reader would expect
  (tested versions, failure modes, concrete examples, trade-offs),
  sections that don't serve the title or the Purpose.
- Keep it short: a few bullets per file.

### Drafting

The aim is to get the first version of the ideas down, without worrying about perfection or spelling.

- Don't comment on spelling, grammar or wording, and don't write prose for the author.
- Point out arguments that are thin or unfinished,
  abstract statements without an example or failure mode,
  and places where the text drifts from its Purpose.

### Revising

The aim is clarity and flow.

- Suggest how to reshape arguments, reorder paragraphs, and cut or add sections.
- Check why-before-how, and the transitions between this file and its neighbours.
- When suggesting a new order, write it out as a list of paragraphs or sections.
- Suggest; don't rewrite.

### Proofreading

- Check grammar, punctuation, word choice, formatting and typos.
- Check the conventions from CLAUDE.md: language tag on every code block,
  figure shortcode with alt text, one sentence per line, no `#` heading in the body,
  link to the official docs on a concept's first mention, tested versions stated.
- Fix small typos directly in the file:
  misspelled words, doubled words, obviously wrong punctuation.
  Keep the author's wording and line breaks; change nothing else.
  List every fix in the report.
- Everything bigger (grammar, word choice, rephrasing) is a suggestion in the report.

## 4. Shared checks (every stage)

### TODOs

- Find every `TODO`, `FIXME`, `XXX` and `TBD` in the file, including inside HTML comments.
- For each, propose a concrete way to resolve it, in one or two lines
  (what to write, which example to use, what to look up).

### Factual claims

Factual claims include versions, API behavior, defaults, limits, guarantees, protocols, and how a product works.

- At outlining, drafting and revising: only flag claims that look wrong or doubtful,
  and say why in one line.
  Don't research every claim at these stages.
- At proofreading: verify every factual claim against a source.
  Don't rely on your memory.
  Use the official docs (docs.camunda.io, via the Camunda docs search tool when it is available),
  release notes, specifications, or source code.
  For each claim, report either the source URL that supports it,
  or what the source says instead,
  or "no source found" if you could not find one.
  Never mark a claim as correct without a source.

## 5. Report

One section per file, in file order:

```markdown
### parts/03-what-idempotent-means.md (Revising)

**Review**
- L12: ...

**TODOs**
- L5 "TODO: Define the guarantee..." → proposal

**Claims**
- L18 "..." → flag or source

**Typo fixes** (proofreading only)
- L7 "proces" → "process"
```

- Refer to lines by number and quote a short fragment, so the author can find them.
- Leave out empty subsections.
- End with a short post-level section:
  missing stage markers, front matter still marked TODO (summary, tags, cover),
  and anything that cuts across files.

## Don'ts

- Don't edit any file except for the proofreading typo fixes above.
- Don't change the stage or Purpose comments.
- Don't change `draft`, commit or push.
