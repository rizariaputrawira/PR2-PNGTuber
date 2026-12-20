# Contributing

Thanks for your interest in PuruPuru PNGTuber. This is a personal project, so replies and merges are best-effort.

By contributing code or documentation, you agree to provide your contribution under the Apache License 2.0 unless you explicitly state otherwise before submitting it.

## Before contributing

- Read [README.md](../README.md), [SECURITY.md](./SECURITY.md), and [SUPPORT.md](./SUPPORT.md).
- Open an issue first to discuss larger changes. You can submit small fixes (typos, documentation improvements, or obvious bug fixes) directly.
- Report vulnerabilities privately as described in [SECURITY.md](./SECURITY.md), not in public issues.
- Submit assets such as images only if you own them or have permission to contribute them.
- Do not include private characters, folders of source assets, exported `.purupuru` files, backups, or screenshots containing personal information.

## Development checks

Run these commands before submitting changes:

```bash
node --check app.js
node --check standalone_drawing_avatar_export/standalone-drawing-avatar.js
node tests/js_runtime_checks.mjs
python -m py_compile scripts/run_local_server.py
python -m py_compile scripts/verify_vendor_checksums.py
python -m py_compile scripts/fetch_fonts.py
python scripts/verify_vendor_checksums.py
python -m unittest tests.test_project_static
```

## Pull request expectations

- Keep each pull request focused on one goal.
- Update the documentation when behavior changes.
- Include before-and-after screenshots for UI changes when useful.
- Keep large refactors separate from feature changes.
- Changes that loosen the local server's bind address restriction (`127.0.0.1`), the Host, Origin, or Referer checks on the OBS helper APIs, or the CSP are not accepted.
- Do not edit `vendor/` directly: it contains bundled third-party files protected by checksums. See [docs/vendor-update.md](../docs/vendor-update.md) for the update procedure.
- Review the license and asset impact of new files. Code and documentation are Apache-2.0; bundled visual assets such as demo images have separate terms ([ASSET_LICENSE.md](../ASSET_LICENSE.md)).
