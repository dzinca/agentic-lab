---
name: update-github-info
description: Refresh the GitHub Info page with practical updates from official GitHub sources.
intent: Keep the GitHub Info page useful and current for developers with concise, source-backed updates.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
tools:
  edit: true
  web-fetch: {}
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    reviewers:
      - mona
    draft: false
    max: 1
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Use web fetch to read both:

- https://github.blog/latest/
- https://github.blog/changelog/

Choose only recent, relevant items that help developers learn GitHub faster. Keep the page concise and practical, preserve its existing editorial focus, and cite the source link for every update based on the GitHub Blog or Changelog. Do not invent details or add items that are not useful to the page.

Edit only `site/content/github-info.md`. Open one non-draft pull request requesting Mona's review with a concise summary of the changes. The configured safe output restricts the PR to that file; do not write directly to the repository or main branch.

If either source cannot be fetched, the notes or page cannot be read, or no meaningful update is supported by the evidence, make no changes and call `noop` with a brief reason. Do not open an empty or speculative pull request.
