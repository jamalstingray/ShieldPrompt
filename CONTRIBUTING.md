# Contributing to ShieldPrompt

Thanks for your interest in improving ShieldPrompt. This guide covers how to
propose changes and how maintainers cut releases.

If you’ve found ShieldPrompt useful, you can also [star the repository](https://github.com/modelpath-dev/ShieldPrompt) to help others find it.

## Workflow

All changes land through pull requests into `stage`. `stage` is promoted to
`main` for each release. Every PR must be approved by a maintainer before it
can be merged.

1. **Fork** the repo (or create a branch if you have write access).
2. **Create a branch** from the project's `stage`. Your fork may only have
   `main`. In your clone, run `git remote -v` and check that `origin` points
   to your fork. If `upstream` already points to this project, skip the
   following command. If the remote is missing, add it with
   ```bash
   git remote add upstream https://github.com/modelpath-dev/ShieldPrompt.git
   ```
   Fetch the current `stage` and start your branch from it.
   ```bash
   git fetch upstream stage
   git switch -c feat/short-description upstream/stage
   ```
3. **Install dev dependencies** in a virtualenv:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -e '.[dev]'
   python -m spacy download en_core_web_sm   # optional, for the name detection test
   ```
4. **Make your changes.** Add or update tests under `tests/` for anything
   user-visible. Keep changes focused — smaller PRs get reviewed faster.
5. **Run the test suite** and make sure it passes:
   ```bash
   pytest -q
   ```
6. **Commit** with a clear message describing the *why*, not just the *what*.
7. **Push to your fork** with `git push -u origin feat/short-description`.
   On GitHub, open a PR from that branch into **modelpath-dev/ShieldPrompt**
   with **stage** as the base branch. Explain what changed and how to verify it.
8. Wait for review. A maintainer must approve before the PR can be merged.

## Code guidelines

- Python 3.9+ compatible.
- New entity types go in `src/shieldprompt/entities.py` plus the matching
  detector (regex or NER-based).
- No unscoped secrets, PII, or customer data in tests or fixtures.
- Keep third-party dependencies minimal. New runtime deps need justification
  in the PR description.

## Reporting bugs / security issues

- **Bugs** — open a GitHub issue with a minimal reproduction.
- **Security issues** — report them privately, see [SECURITY.md](SECURITY.md).

---

## Releases

**Only the project owner (Chandan Kumar) can publish to PyPI.** The PyPI API
token is held by the owner and is not shared. Contributors and other
maintainers cannot cut releases — if a new release is needed, open an issue
requesting one.
