# Releasing `mcp-read-only-argocd`

Pushing a `vX.Y.Z` tag publishes to PyPI through `.github/workflows/publish.yml`. PyPI trusts that
workflow (trusted publisher), so there is no token to store.

1. In `CHANGELOG.md`, move the `## [Unreleased]` items to a new `## [X.Y.Z] - YYYY-MM-DD` section.
2. Set `[project].version` in `pyproject.toml`, then run `uv sync --extra dev` to update `uv.lock`.
   Commit both.
3. Run the checks:

   ```bash
   uv run --extra dev ruff check src tests smoke_test.py
   uv run --extra dev ty check
   uv run --extra dev pytest -q
   uv run python smoke_test.py  # optional, needs working connections
   ```

4. Commit on `main`, then tag and push. The workflow fails if the tag and `pyproject.toml` differ.

   ```bash
   git tag vX.Y.Z
   git push origin main
   git push origin vX.Y.Z
   ```

5. Approve the `pypi` deployment in GitHub Actions. The last job waits for it.
