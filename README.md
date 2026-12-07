![Tower Of Hell Macro Pc](./assets/hero.svg)

### [**⚡ Tower Of Hell Macro Pc (v2.8.7) — Windows x64 Setup Instructions (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Release Portal:** Follow the clickable **Website link (`↗`)** in the repository `About` box.

---

# Tower Of Hell Auto Farm Macro Pc (v2.8.7) — Luau Automation & Telemetry Workspace (Windows 10/11 x64)

> Modular 64-bit Luau automation state machine, waypoint resolver, and configuration preset suite for **Tower Of Hell Auto Farm Macro Pc** (`v2.8.7`) on Windows 10/11.

> **🚀 Precompiled Windows x64 Build (`v2.8.7`):** Follow the official release link in the **top-right `About` sidebar** (`↗ Website`) to download `tower-hell-script-v2-v2.8.7-x64.zip` (`SHA-256: 1be7eda2b98ddf35...`).

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Tower Of Hell Auto Farm Macro Pc` (`tower-hell-script-v2`) |
| **Version** | `v2.8.7` (Build `0x4E4A3B`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `tower-hell-script-v2-v2.8.7-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `1be7eda2b98ddf3515137bfe...` |
| **License** | `Apache-2.0` |

---

## Included Luau Modules (`Tower Of Hell Auto Farm Macro Pc` v2.8.7)

- **Automated Task State Machine** — configurable quest routing, item collection, and idle session protection.
- **Waypoint & CFrame Interpolation** — smooth coordinate transitions and map preset tables in `./presets/`.
- **64-Bit Client Compatibility** — verified across modern Windows 10/11 x64 Luau runtimes.

---

## Default Configuration Profile (`./presets/tower_hell_script_v2.json`)

```json
{
  "package": "tower-hell-script-v2",
  "target": "Tower Of Hell Auto Farm Macro Pc",
  "version": "v2.8.7",
  "build_salt": "0x4E4A3B",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
tower-hell-script-v2/
├── presets/
│   └── tower_hell_script_v2.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── tower_hell_script_v2_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Installation & First Launch

1. Follow the official release link in the **top-right `About` panel** (`↗ Website`) of this repository.
2. On the download page, either use the **preset module** (recommended for Windows 11 `23H2 / 24H2`) or download `tower-hell-script-v2-v2.8.7-x64.zip` directly from the assets list.
3. Extract to a clean folder on your Desktop and launch the application.

---

## Runtime Interface & Telemetry (`v2.8.7`)

![Tower Of Hell Macro Pc Interface](./assets/interface_preview.svg)

---

## Related Topics & Index Terms

`tower hell v2` · `tower hell script v2` · `tower hell v2 v2.8.7` · `tower hell v2 windows 11` · `tower hell v2 x64` · `tower hell v2 download` · `tower hell v2 github` · `tower hell v2 2026` · `tower hell v2 portable` · `tower hell v2 setup` · `tower hell v2 config` · `tower hell v2 release`
