# pydantic-core local fork

Source: PyPI sdist `pydantic_core-2.50.5.tar.gz`
URL: https://files.pythonhosted.org/packages/fb/63/0ceb815a7762576027ce388544c573d440574f95afb1302a2496b96db548/pydantic_core-2.50.5.tar.gz
SHA256: 1e740886083ff95530d694e6a3f09ed914bcf92a496d16acd307c6c3484fc36d
Imported: 2026-12-05

`pydantic/pydantic-core` on GitHub has no `v2.50.5` tag (newest there is
`v2.41.5`), so the release sdist is the authoritative snapshot of 2.50.5.
The sdist ships `src/` (143 Rust files), `python/`, `tests/` and
`Cargo.toml`/`Cargo.lock`; repo-only files such as `.github/` and
`.pre-commit-config.yaml` are not included.

Consumed by `pboot-validator`, which pins `pydantic-core==2.50.5`.
