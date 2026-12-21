# Multi-agent orchestration evaluation

Decision: conditional go for a small MCO read-only proof of concept; no production installation or autonomous execution approved by this document.

## Candidate assessment

- MCO (https://github.com/mco-org/mco), inspected source tree `7ce642193a127f3fac9c68fb10c5d0198d4e837e`, package version 0.13.0: supports Claude Code, Codex CLI, Gemini CLI, GitHub Copilot CLI and Grok Build. Provider authentication is separate. The read-only execution profile maps to native plan/read-only/tool-denial options; this is not a universal OS sandbox. The Copilot auth probe invokes the model with broad tool permission, so do not run the generic doctor against a sensitive working directory or credentials. Do not use yolo or bypass modes.
- Chorus (https://github.com/homilabo/Chorus): rejected for this pilot. Its CLI adapter disables Gemini sandboxing and uses Claude's dangerous permission-skip flag. Grok is not in its provider list.
- No dependency package or third-party installer has been executed.

## Acceptance gates

1. Use an isolated, persistent host with a disposable copy of a public pilot repository, no unrelated user files or production secrets. Use official provider CLI installations and approved native sign-in flows; do not copy browser session cookies or credentials.
2. Pin the reviewed MCO version and source revision; verify dependency lockfile and package provenance before installation. Independently review installer/runtime changes.
3. Validate each provider's entitlement and usage cap; keep paid overage disabled. If a provider is unavailable, skip it rather than switching to paid API or bypassing limits.
4. Start with a dry run and inspect generated provider commands; reject any permission bypass, unexpected network access, or write tools. Run one bounded read-only test in separate workspace/process isolation.
5. Verify provider identity, output provenance, timeouts, reproducibility and actual credit consumption. Compare findings against the repository and existing tests.
6. Only after passing these gates, consider Codex as the conductor and use GitHub issues/PRs as task records. Independent ChatGPT review and owner-controlled merges remain mandatory.

Current state: GitHub Copilot's cloud pilot is independently assigned. MCO and the other provider CLIs have not been installed or authenticated in a persistent execution host. Browser sign-in does not establish a CLI session or ongoing cross-model orchestration.
