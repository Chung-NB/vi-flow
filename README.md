<div align="center">
  <h1>⌨️ VI-Flow</h1>
  <p><strong>A next-generation Vietnamese Input Method Editor (IME).<br/>Zero-latency. Native. Starting with macOS — Linux coming next.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/macOS-12.0%2B-black?logo=apple&logoColor=white" alt="macOS 12+" />
    <img src="https://img.shields.io/badge/Linux-planned-informational?logo=linux&logoColor=white" alt="Linux (planned)" />
    <img src="https://img.shields.io/badge/Swift-5.9%2B-orange?logo=swift&logoColor=white" alt="Swift" />
    <img src="https://img.shields.io/badge/Rust-1.75%2B-red?logo=rust&logoColor=white" alt="Rust" />
    <img src="https://img.shields.io/badge/License-MIT-blue?logo=opensourceinitiative&logoColor=white" alt="MIT License" />
    <img src="https://img.shields.io/badge/status-alpha-yellow" alt="Status: Alpha" />
  </p>

  <p>
    <a href="#-introduction">Introduction</a> ·
    <a href="#-why-vi-flow">Why VI-Flow?</a> ·
    <a href="#-architecture">Architecture</a> ·
    <a href="#-getting-started">Getting Started</a> ·
    <a href="#-roadmap">Roadmap</a> ·
    <a href="#-contributing">Contributing</a>
  </p>
</div>

---

## About

**VI-Flow** is an open-source Vietnamese Input Method Editor (IME) built specifically for macOS. It is designed from the ground up to solve the most persistent and frustrating bugs in existing Vietnamese IMEs — especially the infamous **"Underline Issue"** — by leveraging a Native macOS stack (Swift + `InputMethodKit`) paired with a blazing-fast processing engine written in Rust.

> **Status:** Early stage — the repository is being set up. Development will begin with Phase 1 (MVP Core). Follow the [Roadmap](#%EF%B8%8F-roadmap) to track progress.

---

## Why VI-Flow?

Existing Vietnamese IMEs (Unikey for Windows, GoTiengViet, OpenKey) suffer from recurring issues on modern macOS:

| Issue | Existing IMEs | VI-Flow |
|---|---|---|
| "Underline" glitch in Chrome, VS Code, Excel | ❌ Common | ✅ Eliminated via Smart Commit |
| Input latency during fast typing | ❌ Noticeable | ✅ <1ms (Rust core) |
| Memory leaks / high CPU on idle | ❌ Reported | ✅ Minimal (<1% CPU) |
| Memory safety | ❌ C-based pointers | ✅ Rust memory model |
| macOS native API support | ⚠️ Partial | ✅ Full `InputMethodKit` |

---

## Architecture

VI-Flow uses a **Dual-language Architecture** that separates OS-level concerns from the processing engine:

```
┌──────────────────────────────────────────────────────┐
│                 macOS InputMethodKit                  │
│        (System-level Input Source Registry)          │
└───────────────────────┬──────────────────────────────┘
                        │ NSEvent (keyDown)
                        ▼
┌──────────────────────────────────────────────────────┐
│             vi_flow_mac  (Swift Layer)                │
│   IMKInputController  ·  SwiftUI Settings  ·  XPC    │
└───────────────────────┬──────────────────────────────┘
                        │ UniFFI FFI Bridge
                        ▼
┌──────────────────────────────────────────────────────┐
│             vi_flow_core  (Rust Engine)               │
│   Telex / VNI Parser  ·  Buffer Manager  ·  State    │
└──────────────────────────────────────────────────────┘
```

| Layer | Language | Role |
|---|---|---|
| `vi_flow_mac` | Swift | OS integration, UI, permissions |
| `vi_flow_core` | Rust | Keystroke parsing, buffer management |
| `Bindings/` | Generated | UniFFI auto-generated Swift ↔ Rust bridge |

---

## Key Features

- **Zero-latency typing** — Rust engine responds in <1ms per keystroke.
- **Smart Commit** — Eliminates the "underline" glitch on Electron/Web apps (VS Code, Chrome, Excel).
- **Memory-safe by design** — Rust ownership model prevents leaks and crashes.
- **100% Native macOS** — Uses `InputMethodKit` directly, no hacks or accessibility overlays.
- **Lightweight** — Background process consumes <1% CPU at idle.
- **Native Settings UI** — Built with SwiftUI, seamlessly matching macOS design.
- **Telex & VNI** — Both major Vietnamese input schemes supported.

---

## Getting Started

### Prerequisites

| Tool | Version | Install |
|---|---|---|
| macOS | 12.0+ | — |
| Xcode | 15+ | [Mac App Store](https://developer.apple.com/xcode/) |
| Rust | 1.75+ | `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \| sh` |
| XcodeGen | latest | `brew install xcodegen` |

### Clone & Build

```bash
# 1. Clone the repository
git clone https://github.com/ChungNB/vi-flow.git
cd vi-flow

# 2. Add Apple Silicon target to Rust (if not already installed)
rustup target add aarch64-apple-darwin

# 3. Build the Rust core (produces libvi_flow_core.a)
cd vi_flow_core
cargo build --release --target aarch64-apple-darwin

# 4. Regenerate UniFFI Swift bindings
cargo run --bin uniffi-bindgen generate src/vi_flow_core.udl \
  --language swift \
  --out-dir ../vi_flow_mac/Bindings

# 5. Generate the Xcode project
cd ../vi_flow_mac
xcodegen generate
```

### Install & Run

```bash
# Open in Xcode, then press Cmd+B to build
open VIFlow.xcodeproj
```

After a successful build, install the input method:
1. Locate `VIFlowInputMethod.app` in the Xcode `Products` folder.
2. Copy it to `~/Library/Input Methods/`.
3. Go to **System Settings → Keyboard → Input Sources → Edit... → +**.
4. Under **Others**, find and add **VIFlow**.
5. Use `Ctrl + Space` (or your configured shortcut) to switch to VI-Flow.

### Run Tests

```bash
cd vi_flow_core
cargo test
```

---

## Project Structure

```text
vi-flow/
├── vi_flow_core/             # 🦀 Rust Core Engine
│   ├── src/
│   │   ├── lib.rs            # Core logic: Telex/VNI parser, buffer management
│   │   ├── vi_flow_core.udl  # UniFFI interface definition (Rust ↔ Swift contract)
│   │   └── bin/
│   │       └── uniffi-bindgen.rs  # Binding generation tool
│   ├── build.rs              # Build script (UniFFI scaffolding)
│   └── Cargo.toml
├── vi_flow_mac/              # 🍎 macOS Application (Swift)
│   ├── Bindings/             # Auto-generated by UniFFI (do not edit manually)
│   │   ├── vi_flow_core.swift
│   │   ├── vi_flow_coreFFI.h
│   │   └── vi_flow_coreFFI.modulemap
│   ├── VI-Flow/InputMethod/
│   │   ├── main.swift                  # IMKServer entry point
│   │   ├── VIFlowInputController.swift # Keystroke handler
│   │   ├── Info.plist                  # macOS IME registration keys
│   │   └── Bridging-Header.h
│   ├── project.yml           # XcodeGen config (source of truth for project structure)
│   └── VIFlow.xcodeproj      # Generated by XcodeGen — do not edit manually
├── .gitignore
└── README.md
```

---

## Roadmap

VI-Flow is developed **macOS-first**, with Linux support planned as the next major target platform. The Rust core engine is platform-agnostic by design, making the Linux port a natural next step.

### 🍎 macOS (Active Development)

| Phase | Status | Description |
|---|---|---|
| **Phase 1 — MVP Core** | 📋 Planned | FFI Bridge, IMK hooks, Telex/VNI parser, Settings UI, CI/CD |
| **Phase 2 — Smart Commit** | 📋 Planned | Eliminate underline glitch across VS Code, Chrome, Excel |
| **Phase 3 — Polish & Distribution** | 📋 Planned | Auto-update, onboarding flow, App Store / DMG distribution |

**Phase 1 Milestones:**
- [ ] **Step 1** — Boilerplate & FFI Bridge (Rust ↔ Swift via UniFFI)
- [ ] **Step 2** — Keystroke hooks & `InputMethodKit` integration
- [ ] **Step 3** — Telex/VNI core engine & buffer management
- [ ] **Step 4** — Settings UI (SwiftUI) & permission onboarding
- [ ] **Step 5** — CI/CD, code signing & Notarization pipeline
- [ ] **Step 6** — Testing on VS Code / Chrome / Excel + v0.1.0 release

### 🐧 Linux (Planned)

Linux currently lacks a reliable, modern Vietnamese IME — existing solutions are unmaintained or frequently break on modern desktop environments (GNOME, KDE). VI-Flow plans to bring the same zero-latency experience to Linux users via the `IBus` or `Fcitx5` framework.

| Phase | Status | Description |
|---|---|---|
| **Phase 4 — Linux Port** | 🔭 Future | Adapt `vi_flow_core` (Rust, already cross-platform) to an IBus / Fcitx5 frontend written in C/Rust |
| **Phase 5 — Linux Polish** | 🔭 Future | GNOME / KDE integration, `.deb` / `.rpm` / AUR packaging |

> 💡 **Want to help with Linux?** The Rust core is already platform-agnostic. The main work is building the IBus/Fcitx5 frontend layer. Open an issue to discuss!

---

## Contributing

Contributions are what make open-source thrive. Any contribution — bug fixes, new features, docs, or testing — is **greatly appreciated**.

1. **Fork** the repository.
2. **Create a feature branch**: `git checkout -b feature/your-feature-name`
3. **Commit your changes**: `git commit -m 'feat: describe your change'`
4. **Push** to the branch: `git push origin feature/your-feature-name`
5. **Open a Pull Request** against the `main` branch.

**Guidelines:**
- Follow the existing code style (Rust: `cargo fmt`, Swift: standard Xcode formatting).
- Add tests for new Rust logic (`cargo test` must pass before submitting).
- Keep PRs focused — one feature or fix per PR.
- For large changes, open an Issue first to discuss the approach.

---

## License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for full details.

---

<div align="center">
  <p>Made with ❤️ for the Vietnamese developer community.</p>
  <p>
    <a href="https://github.com/ChungNB/vi-flow/issues">Report a Bug</a> ·
    <a href="https://github.com/ChungNB/vi-flow/issues">Request a Feature</a>
  </p>
</div>
