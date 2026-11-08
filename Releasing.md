# Releasing

Maintainer steps for publishing a new version of Manifest. Users do not need this page.

1. Choose the new number (e.g. `1.1.0`) and update it in three places: `app/version.py`, the `org.opencontainers.image.version` label in `Dockerfile`, and a new `## [1.1.0] - YYYY-MM-DD` section at the top of `CHANGELOG.md`.
2. Run `python -m pytest tests`. It fails if those three disagree.
3. Commit, tag and push:
   ```bash
   git commit -am "Release 1.1.0"
   git tag -a v1.1.0 -m "Manifest 1.1.0"
   git push origin main --tags
   ```
4. The GitHub Actions workflow then tests, builds and publishes the image (`1.1.0`, `1.1` and `latest`) and creates the GitHub release from the changelog. Nothing else to do.