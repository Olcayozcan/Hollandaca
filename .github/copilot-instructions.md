# Repository collaboration instructions

This repository is a Dutch vocabulary flashcard PWA. The application is in `index.html`, the web app manifest is `manifest.json`, and the offline service worker is `sw.js`. Preserve the existing straightforward static architecture unless a task explicitly requires otherwise.

## Roles and workflow

- ChatGPT coordinates requirements, prioritization, acceptance criteria, and independent final review.
- GitHub Copilot implements assigned repository issues on a separate branch and opens a pull request.
- Treat the GitHub issue and its acceptance criteria as the shared task record. Keep changes narrowly scoped; ask about ambiguous requirements in the issue.
- Include a concise PR summary, files affected, tests actually run and results, and any limitations or manual verification required.
- Do not merge your own PR, change deployment settings, introduce external paid services, or add secrets. Do not approve a release solely on the basis of AI recommendations.
- Never copy private notes, personal context, credentials or tokens into this public repository.

## Multi-model pilot (manual dispatch until verified)
 
- Claude provides a second, independent code review; assess the diff, potential regressions and coverage, without writing to the implementation branch.
- Gemini provides documentation and research verification when the task needs it; return primary-source links and distinguish confirmed facts from assumptions.
- Grok evaluates current trends or alternative approaches when useful; verify claims independently and do not treat social posts as definitive evidence.
- Route only tasks that need a given model. Do not send all prompts to every model.
- Return each model's result to the issue or review with model name, scope, evidence, status, limitations and a proposed next action. ChatGPT resolves conflicting findings against the actual code and tests.
- A task is complete only after implementation, independent review and acceptance criteria are verified. No auto-merge or deployment.
- No separate paid API, extra credits, metered overage or new subscriptions without explicit approval; verify available included credits and spending limits before agent execution. Start with one pilot. No tokens or credentials in repository files or issues.
- This is a workflow specification, not proof that external accounts are connected or that automated cross-provider dispatch is operational.
 
## Quality gates

- Preserve mobile UI, existing flashcard progress, local storage and offline functionality.
- Verify HTML/JS syntax, the manifest, service-worker caching and existing application behavior when relevant. If browser tests are unavailable, say so explicitly.
- Validate Dutch and Turkish language changes; do not invent translations or claim a source was checked when it was not.
- Prefer small changes and minimal dependencies. Flag security, privacy and accessibility issues with the affected file and a concrete remediation.
- Report blockers immediately. Do not claim work is complete without evidence.

Only the project owner or their authorized reviewer decides whether to merge and release.
