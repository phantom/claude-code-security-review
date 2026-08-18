# Repository instructions

## Purpose
This repository provides a GitHub Action that uses Claude Code to review trusted pull requests for security vulnerabilities, filter false positives, and publish findings.

## Layout
- `action.yml`: GitHub Action interface and execution definition.
- `claudecode/`: Python audit, prompting, filtering, parsing, API client, tests, and evaluation tooling.
- `scripts/`: Bun-based scripts and tests used by the action.
- `docs/`: custom scan and false-positive filtering documentation.
- `.github/workflows/`: integration tests and the repository's own security review workflow.

## Development and validation
CI uses Python 3.10, Node.js 20, and Bun.

- Install Python dependencies: `pip install pytest pytest-cov` then `pip install -r claudecode/requirements.txt`
- Run Python tests with coverage: `PYTHONPATH="$PYTHONPATH:$PWD" pytest claudecode -v --cov=claudecode --cov-report=term-missing`
- Install script dependencies: `(cd scripts && bun install)`
- Run script tests: `(cd scripts && bun test)`

The local evaluation workflow requires Python 3.9+, Git 2.20+, the GitHub CLI, `ANTHROPIC_API_KEY`, and optionally `GITHUB_TOKEN`; see `claudecode/evals/README.md`. The action is not hardened against prompt injection and should only review trusted pull requests.
