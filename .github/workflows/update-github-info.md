---
name: update-github-info
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit:
  web-fetch:
  github:
    mode: local
    toolsets: [repos]
network:
  allowed:
    - github.blog
    - github.com
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    draft: false
    reviewers:
      - Mona
---

# Update GitHub Info

Review the repository guidance and the latest public GitHub information, then update the website content.

1. Read `notes/mona-notes.md` from this repository with the GitHub repository API tools. Do not use terminal, CLI, or shell commands to read repository guidance or reference files.
2. Read `site/content/github-info.md` from this repository with the GitHub repository API tools.
3. Use the `web-fetch` tool to fetch and review:
   - https://github.blog/latest/
   - https://github.blog/changelog/
4. Update only `site/content/github-info.md` using the existing homepage themes and Mona's editorial notes. Keep summaries short and practical, prefer useful developer guidance, and mention the source whenever a change comes from the GitHub Blog or GitHub Changelog.
5. Preserve existing content unless it is outdated or needs a concise improvement. Do not add speculation or unsupported claims.
6. Use the `create-pull-request` safe output to open a pull request for Mona to review. Give the pull request a clear title and summary of the sources used and changes made.
7. If no meaningful update is supported by the fetched sources, do not create a pull request. Report that no change was needed.
