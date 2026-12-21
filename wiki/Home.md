# SigmaOS-pkgsrc

NetBSD pkgsrc wrapper for SigmaOS. Bootstraps pkgsrc from the official NetBSD master site and provides pkgsrc‑style installs (pkgin install <pkg>) while tracking installs in the SigmaOS solver DB. Intended for advanced users who want a pkgsrc‑based package manager on non‑glibc systems (e.g., Alpine musl).

## Overview

`SigmaOS-pkgsrc` — NetBSD pkgsrc wrapper for SigmaOS. Bootstraps pkgsrc from the official NetBSD master site and provides pkgsrc‑style installs (pkgin install <pkg>) while tracking installs in the SigmaOS solver DB. Intended for advanced users who want a pkgsrc‑based package manager on non‑glibc systems (e.g., Alpine musl). It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, AAA-tested code, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
