# pboot-validator-core

The Rust validation core behind `pboot-validator`, forked from `pydantic-core`
2.50.5.

## Provenance

Source: PyPI sdist `pydantic_core-2.50.5.tar.gz`
URL: https://files.pythonhosted.org/packages/fb/63/0ceb815a7762576027ce388544c573d440574f95afb1302a2496b96db548/pydantic_core-2.50.5.tar.gz
SHA256: 1e740886083ff95530d694e6a3f09ed914bcf92a496d16acd307c6c3484fc36d
Imported: 2026-12-05

`pydantic/pydantic-core` on GitHub has no `v2.50.5` tag (newest there is
`v2.41.5`), so the release sdist is the authoritative snapshot of 2.50.5. The
sdist ships `src/` (143 Rust files), `python/`, `tests/`, `Cargo.toml` and
`Cargo.lock`; repo-only files (`.github/`, `.pre-commit-config.yaml`,
`rust-toolchain`) are not included, so the workflow below was written from
scratch.

## What changed against upstream

- Distribution name `pydantic-core` → `pboot-validator-core`, crate name
  `pydantic-core` → `pboot-validator-core`, lib name `_pydantic_core` →
  `pboot_validator_core`.
- Extension module `pydantic_core._pydantic_core` → `pboot_web.validator._core`
  (maturin `module-name`, `#[pymodule] mod _core`, every `#[pyclass(module=...)]`
  declaration).
- Python layer moved from `python/pydantic_core/` to
  `python/pboot/validator/core/` (`__init__.py`, `core_schema.py`, `py.typed`)
  and the type stubs to `python/pboot/validator/_core/`. The package therefore
  lives inside the `pboot_web.validator` directory owned by `pboot-validator`, so
  the two distributions are meant to be installed together.
- `typing_extensions` → `pboot_web.typing`.
- `common/missing_sentinel.rs` resolves `MISSING` from `pboot_web.validator.core`
  instead of `pydantic_core`.
- `tests/conftest.py` aliases the new modules back to the `pydantic_core` import
  path, so the upstream suite stays a verbatim copy and remains diffable.

## Building locally

```bash
maturin develop                      # needs rustc >= 1.88
maturin build --release --out dist   # wheels
maturin sdist --out dist             # sdist
```

This machine's default toolchain is rustc 1.84, which is too old for the
`edition = "2024"` crates here; build with `RUSTUP_TOOLCHAIN=nightly`.

## Publishing

`.github/workflows/publish.yml` builds the matrix (manylinux x86_64/aarch64,
musllinux x86_64/aarch64, macOS x86_64/aarch64, Windows x64, CPython 3.10–3.14)
plus an sdist and uploads through PyPI Trusted Publishing. Push a `v*` tag or
run the workflow manually.

Consumed by `pboot-validator`, whose `dependencies` list `pboot-validator-core`.