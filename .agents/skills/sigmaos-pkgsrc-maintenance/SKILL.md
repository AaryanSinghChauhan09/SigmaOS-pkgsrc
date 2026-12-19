---
name: sigmaos-pkgsrc-maintenance
description: "Maintain SigmaOS-pkgsrc (sigmaos): NetBSD pkgsrc wrapper for SigmaOS. Bootstraps pkgsrc from the official NetBSD master site and provides pkgsrc‑style installs (pkgin install <pkg>) while tracking installs in the SigmaOS solver DB. Intended for advanced users who want a pkgsrc‑based package manager on non‑glibc systems (e.g., Alpine musl)."
---

# SigmaOS-pkgsrc Maintenance & Parity Skill

Use this skill whenever modifying `SigmaOS-pkgsrc` code, manifests, tests, or documentation.

## 1. Current Component Status (Observed)

- **Component:** `SigmaOS-pkgsrc` · **Version:** `1.0.0` · **Category:** `sigmaos` · **Maturity:** `Stable`
- **Primary Language:** `Rust` · **Source Files:** 1 (50 non-empty LOC) · **Dedicated Test Files:** 1
- **Rust Safety Guard (`#![forbid(unsafe_code)]`):** Yes
- **Provides:** `package_manager`
- **Depends On:** None declared
- **Test Evidence:** Wrapper scripts tested on target distro
- **Next Milestone:** Integration with sigmaos-pm dispatcher

## 2. Source of Truth

- `COMPONENT.toml`: component contract (`provides`, `depends_on`), version, and maturity.
- `STATUS.md` & `wiki/`: current working status, connections, and dated roadmap.
- `tools-sigmaos.sh`: fleet interconnect hook.
- Key source files: `src/main.rs`

## 3. Domain Rules & Open-Source OS Parity (Kernel, Bootloader & Hardware Abstraction)

- **Competitor Parity Benchmarks (Internal Reference Only):** Arch/Linux LTS & hardened kernels, FreeBSD/OpenBSD kernel isolation, Redox/seL4 capability microkernel & Tock capsule patterns, systemd-boot/GRUB/Limine.
- **SigmaOS Core Mandates:**
  - **No Demo & No Stub:** ship real, tested code; never leave `todo!()` or dummy outputs.
  - **SigmaOS Identity Only:** never leak upstream/external project names into shipped code, comments, or UI. Maintain `GPL-3.0-or-later`.
  - **SOLID, GRASP & Systems Discipline:** Single Responsibility, Interface Segregation, Separation of Mechanism & Policy, Fail-Fast, Secure Defaults, DRY/KISS/YAGNI.
  - **Git & Security Hygiene:** single `main` branch (feature branches only for isolated tests, merged after passing), zero hardcoded secrets, no stale tags/releases.
- **Domain-Specific Rules:**
  - Enforce strict memory discipline, deterministic error handling, and explicit hardware/ABI boundaries.
  - Keep kernel/boot configuration declarative and swappable across Linux LTS/hardened and BSD-track targets.
  - Validate boot parameters, partition UUIDs, and firmware paths fail-fast before mutating boot state.
  - Never hardcode host-specific device paths or weaken Secure Boot / signature verification defaults.

## 4. Known Gaps & Competitor Parity Checklist

- [ ] Verify swappable kernel/bootloader contract in `COMPONENT.toml` and `tools-sigmaos.sh`.
- [ ] Add deterministic parser/config validation tests (including malformed boot entries and failure paths).
- [ ] Document hardware/QEMU boot verification evidence in `STATUS.md` and `wiki/`.

## 5. Mandatory Verification Gate

Run these checks before committing or marking any change done (never report a check as passing unless run on the final tree):

```sh
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo build
cargo test
```

When `[contract]` (`provides` or `depends_on`) changes, also run `make verify` in `SigmaOS`.
