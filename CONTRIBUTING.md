# Contributing to Kanni2D

Thank you for your interest in contributing to **Kanni2D**!

## Clean-Room & Quality Standards

Kanni2D is a **100% clean-room Rust** project. All contributions must follow these principles:

- **Zero proprietary code or assets**: Never copy proprietary source code, binaries, shaders, textures, or icons from third-party editors or SDKs.
- **Safe, deterministic Rust**: Keep `kanni-math`, `kanni-formats`, `kanni-core`, and `kanni-anim` free of `unsafe`; avoid `unwrap()` on untrusted files or I/O; keep iteration deterministic (`Vec` / `BTreeMap`).
- **Format & math verification**: Changes to `.moc3`, `.cmo3`, `.can3`, `.psd`, physics, or deformer math should include unit or differential tests.

## Before Opening a Pull Request

Run the standard workspace checks locally:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

## Pull Request Workflow

1. Fork or branch from `main` using a descriptive branch name (`feat/...`, `fix/...`, `docs/...`).
2. Keep commits focused and well-scoped.
3. Fill out the Pull Request template with a clear summary, screenshots (for UI/rendering changes), and test results.
