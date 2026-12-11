# Contributing to APEX Racing

APEX uses GPL-3.0-only. By submitting a contribution, you agree that you have the right to submit it under the project's license. Preserve third-party copyright and license notices.

## Development workflow

- Discuss substantial changes in an issue before implementation.
- Fork the repository and develop changes on a separate branch.
- Keep pull requests focused; include the rationale, relevant tests and known limitations.
- Preserve save compatibility, touch controls and unrelated gameplay systems unless a change is explicitly intended.
- Do not commit credentials, signing keys, player data or assets without redistribution permission.

## Quality gates

- Run relevant regression tests, including AI race completion, lap times, collision behavior and save migration.
- For networking changes, exercise latency, jitter, packet loss and reconnection.
- Avoid runtime instrumentation overhead and demonstrate performance on target Android hardware when relevant. Clearly separate headless results from device measurements.
- Document any remaining regressions or untested scenarios; do not label unverified results as passing.

Stable releases require maintainer approval, matching corresponding source and build instructions, and verified signed release artifacts. See [release procedure](docs/RELEASING.md).
