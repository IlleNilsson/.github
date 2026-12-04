# Xmip repository defaults

This special public repository supplies organization-wide GitHub defaults for public Xmip repositories owned by [xmip-io](https://github.com/xmip-io) when a repository does not define its own file.

The authoritative Xmip integration and architecture repository remains [xmip-io/Xmip](https://github.com/xmip-io/Xmip).

## Authoritative sources

- [Repository model](https://github.com/xmip-io/Xmip/blob/main/doc/architecture/repository-model.md)
- [Architecture manifest](https://github.com/xmip-io/Xmip/blob/main/architecture.toml)
- [Decision records](https://github.com/xmip-io/Xmip/blob/main/doc/decision/README.md)
- [Governance](https://github.com/xmip-io/Xmip/blob/main/GOVERNANCE.md)

## Scope

This repository contains contribution, security, support, issue and pull-request defaults. It contains no Xmip product source.

The reusable Rust verification workflow is versioned through the `v1` branch and can run only when another repository calls it. The template provides a manual-only caller; neither workflow has a push, pull-request or scheduled trigger.

The ordered verification stages are formatting, semantic analysis, linting, compilation and linking, and test execution. Packaging and publishing are intentionally absent.
