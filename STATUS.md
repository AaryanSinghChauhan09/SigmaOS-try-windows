# SigmaOS-try-windows — Status, Connections & AI Agent Development Rules

> **Last Inspected:** 2026-12-08 | **Component ID:** `sigmaos-try-windows` | **License:** `GPL-3.0-or-later`

## 1. Current Working Status

- **Description:** Try SigmaOS from Windows (WSL/boot)
- **Working State:** **Implemented & Tested**
- **Component Metadata:** Name `SigmaOS-try-windows` · Version `0.1.0` · Kind `try_live` · Category `Utilities`
- **Declared Maturity:** `Unspecified` | **Active Registry (`COMPONENTS-ACTIVE.toml`):** No
- **Test Evidence:** 1 dedicated test file(s) under tests/
- **Next Milestone:** Tracked under `## What's next` below
- **Primary Language & Build:** `Rust` (`Cargo.toml`)
- **Codebase Footprint:** 3 source file(s), 210 non-empty LOC, 1 dedicated test file(s), Unit/Inline Tests: Yes
- **Rust Safety Guard:** Yes (`#![forbid(unsafe_code)]` present)
- **CI Workflows:** `ci.yml`, `component-ci.yml`
- **Git State:** Branch `main` · Remote `https://github.com/AaryanSinghChauhan09/SigmaOS-try-windows.git` · Last Commit: `6126e06 (2026-12-07) chore: mark consolidated (scaffold stub removal)` · Dirty Paths: 2

## 2. Connection Status (SigmaOS Fleet Interconnectivity)

- **Provides:** None declared
- **Consolidation / Suite Status:** Standalone (not part of a consolidated suite in `CONSOLIDATION.toml`)
- **Fleet Control Plane (`SigmaOS`):** `tools-sigmaos.sh` Present · `AGENTS.md` Present · `COMPONENTS.toml` Registered
- **GitHub Wiki Staging (`wiki/`):** Present (WARNING: contains unreplaced `$comp` placeholder)
- **Reverse Dependents (0):** None
- **Declared Dependencies (1, 0 unresolved):**
- `SigmaOS-system` -> Resolved to sibling `SigmaOS-system` (Maturity: `Implemented`, LOC: 535)

## 3. AI Agent Rules for Future Development

### 3.1 Core SigmaOS Engineering Rules (Mandatory)

- **No Demo & No Stub:** Every scaffold or placeholder must be upgraded to real, tested, production-ready code. Never leave `todo!()`, `unimplemented!()`, or dummy outputs.
- **SigmaOS Identity Only:** Shipped code, comments, UI strings, and docs must carry SigmaOS identity only — never reference upstream/external project names in shipped code or UI.
- **Verification Gate:** Before marking any change done:
  - Enforce `#![forbid(unsafe_code)]` in crate root (`src/lib.rs` / `src/main.rs`).
  - Run `cargo fmt --all -- --check`, `cargo clippy --all-targets --all-features -- -D warnings`, `cargo build`, and `cargo test`.
- **Testing Standard (AAA + FIRST):** Write Fast, Isolated, Repeatable, Self-Validating, Timely tests using Arrange-Act-Assert, including deterministic failure-path tests.
- **Security & Git Hygiene:** Single `main` branch (feature branches only for tested work, merged after tests pass). Never commit secrets/keys/tokens; use env vars or SigmaOS secret manager. Maintain `GPL-3.0-or-later` licensing and SOLID/DRY/KISS/YAGNI principles.
- **Registry Sync:** Keep `COMPONENT.toml` truthful and run `make verify` in `SigmaOS` when changing `[contract]` `provides` or `depends_on`.

### 3.2 Domain-Specific Rules (Bootloader, Kernel & Hardware Abstraction)

Architectural and reliability patterns inspired by mature open-source components in this domain:

- **Comparable Open-Source Inspirations:** systemd-boot & GRUB2 (boot slot & loader contracts); RAUC & Mender (atomic A/B rootfs & rollback counters); Redox OS & TockOS (safe-Rust OS/driver isolation).

- Enforce atomic state transitions (write-temp + fsync + rename) for boot slot metadata, BCD/BLS entries, and rollback counters.
- Never panic or unwrap on hardware/firmware/ACPI/PCI probe inputs; return explicit typed errors and degrade gracefully.
- Keep `#![forbid(unsafe_code)]` wherever possible; if hardware MMIO/FFI is ever required in isolated crates, document safety invariants.
- Include deterministic failure-path tests simulating power loss, corrupted slot headers, and automatic rollback.

## 4. Future Development Plan (Open-Source Inspired Roadmap)

### 4.1 Immediate Actions (Stabilize & Verify)

- [ ] Replace `$comp` template placeholders in `wiki/` and sync to the SigmaOS GitHub Wiki.

### 4.2 Architecture & Feature Roadmap (Bootloader, Kernel & Hardware Abstraction)

1. Harden atomic boot-slot/state persistence with fsync barriers, checksummed headers, and deterministic rollback counters (RAUC/systemd-boot pattern).
2. Add QEMU/OVMF hardware-in-the-loop and fault-injection tests covering corrupted metadata and partial-write recovery.
3. Integrate cleanly with `SigmaOS-system` and `SigmaOS-ISO` boot profiles for end-to-end verified boot.

<!-- sigmaos-whats-next:begin -->

## What's next

- **Declared maturity:** `Implemented`
- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

<!-- sigmaos-whats-next:end -->
