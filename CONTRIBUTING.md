# Contributing

Thank you for helping the SQ Robot community.

## Scope

This public repository is for community documentation, feedback and approved
public contributions. It does not contain production infrastructure, the
anti-cheat engine, credentials, real player data or private server information.

## Before you start

1. Read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), [SECURITY.md](SECURITY.md) and
   [ROADMAP.md](ROADMAP.md).
2. Check open issues for an existing report; do not duplicate.
3. For code, fork the repository and use a small branch.
4. For a suspected secret, credential, personal-data or security issue, stop
   and use the private process in [SECURITY.md](SECURITY.md).

## Pull requests

- Keep the change focused; no unrelated refactors or new runtime dependencies
  without maintainer approval.
- Do not commit `.env`, logs, databases, screenshots, tokens, real player
  identifiers or server addresses.
- Include the exact commands, exit codes and pass/fail/skip counts.
- State whether CI passed, failed, was not run or is `startup_failure`; do not
  claim local tests are CI.
- Do not merge your own PR; do not push to `main` or force-push shared branches.
- `CODEOWNERS` is advisory unless a real branch protection rule is active.

## Review

Maintainers review scope, safety, evidence and public-safety. A PR may be closed
if it exposes private information, expands into private infrastructure, or
cannot be verified. Acceptance is not production deployment.
