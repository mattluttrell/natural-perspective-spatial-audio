# Releasing

Cutting a release is **push a version tag**. GitHub Actions builds the wheel +
sdist and publishes them to PyPI automatically — there is no token to manage and
no `twine` to run by hand.

## Steps

1. **Bump the version** in two places (keep them identical):
   - `pyproject.toml` → `version`
   - `src/spatial_standards/__init__.py` → `__version__`

   Use [SemVer](https://semver.org): patch (`0.1.2` → `0.1.3`) for fixes, minor
   (`0.1.x` → `0.2.0`) for features. Between releases, `main` carries a
   `X.Y.Z.dev0` version so it isn't sitting on a published number.

2. **Update `CHANGELOG.md`** — turn the top `## vX.Y.Z — unreleased` section into
   the release, or add one.

3. **Commit** the bump + changelog to `main`.

4. **Tag and push** — this is what publishes:

   ```bash
   git tag -a vX.Y.Z -m "vX.Y.Z — <one line>"
   git push origin vX.Y.Z
   ```

   `.github/workflows/publish.yml` triggers on `v*` tags, builds, and uploads to
   PyPI via **Trusted Publishing** (OIDC — no stored secret).

5. **Verify** it went live (~2–4 min):

   ```bash
   curl -s https://pypi.org/pypi/natural-perspective-spatial-audio/json \
     | python3 -c "import json,sys; print(json.load(sys.stdin)['info']['version'])"
   ```

   If it doesn't appear, check the **Actions** tab for a failed run.

6. **GitHub Release** — with the `gh` CLI, from the changelog section:

   ```bash
   gh release create vX.Y.Z --title "vX.Y.Z" --notes-file notes.md --verify-tag
   gh run list --limit 3          # the "Publish to PyPI" run should be green
   ```

   Nice-to-have, not required for install.

7. **Back to development** — bump both version fields to the next
   `X.Y+1.0.dev0` and open a new `## vX.Y+1.0 — unreleased` changelog section,
   so `main` never sits on a published number.

## One-time setup (already done)

PyPI Trusted Publisher, configured at PyPI → project → *Settings → Publishing*:

| Field | Value |
|---|---|
| Owner | `mattluttrell` |
| Repository | `natural-perspective-spatial-audio` |
| Workflow filename | `publish.yml` |
| Environment name | `pypi` |

## If a release is broken

PyPI versions are immutable — you can't overwrite one. **Yank** it instead
(PyPI → project → *Manage → Releases* → version → *Yank*): it stays installable
if explicitly pinned, but pip stops choosing it. Then ship a fixed patch version.

## Is a release due?

`scripts/release_check.py` answers that unattended: commits and changelog
since the last tag versus PyPI, plus a fresh `pip install` of the *published*
package into a venv, run end to end on CPU (and one model call), so a
dependency that breaks new users shows up within the month. It runs monthly on
matt-kitchen (user timer `natural-perspective-check.timer`, 1st at 07:00),
pushes this checkout's `main` to origin first (the check reads `origin/main`),
and emails the report; run it by hand with `scripts/release_check.py --skip-smoke`
for the quick version or without the flag for the full 15–20 minute check.

## Notes

- **Supported Python: 3.11+.** yt-dlp dropped Python 3.10 on 2026-10-26, so a
  3.10 install is stuck on a yt-dlp that YouTube has since broken. The `[full]` extra pulls PyTorch + `torchcodec`
  (its audio I/O links the system FFmpeg the user installs), so a `[full]`
  install works on current Pythons including 3.13/3.14.
- FFmpeg is a **system** dependency (`brew install ffmpeg` / `apt install
  ffmpeg`), not a Python package — see `README.md`.
