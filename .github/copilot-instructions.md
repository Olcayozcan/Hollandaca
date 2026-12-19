# Repository collaboration instructions

This repository is a Dutch vocabulary flashcard PWA. The application is in `index.html`, the web app manifest is `manifest.json`, and the offline service worker is `sw.js`. Preserve the existing straightforward static architecture unless a task explicitly requires otherwise.

## Roles and workflow

- ChatGPT coordinates requirements, prioritization, acceptance criteria, and independent final review.
- GitHub Copilot implements assigned repository issues on a separate branch and opens a pull request.
- Treat the GitHub issue and its acceptance criteria as the shared task record. Keep changes narrowly scoped; ask about ambiguous requirements in the issue.
- Include a concise PR summary, files affected, tests actually run and results, and any limitations or manual verification required.
- Do not merge your own PR, change deployment settings, introduce external paid services, or add secrets. Do not approve a release solely on the basis of AI recommendations.
- Never copy private notes, personal context, credentials or tokens into this public repository.

## Quality gates

- Preserve mobile UI, existing flashcard progress, local storage and offline functionality.
- Verify HTML/JS syntax, the manifest, service-worker caching and existing application behavior when relevant. If browser tests are unavailable, say so explicitly.
- Validate Dutch and Turkish language changes; do not invent translations or claim a source was checked when it was not.
- Prefer small changes and minimal dependencies. Flag security, privacy and accessibility issues with the affected file and a concrete remediation.
- Report blockers immediately. Do not claim work is complete without evidence.

Only the project owner or their authorized reviewer decides whether to merge and release.
