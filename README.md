# Ultrakill‑BepInEx‑Loader‑Pack‑Optimizer‑Tweaker

*Author: IntersectScholar*

A lightweight tool that streamlines BepInEx loader packs for **Ultrakill**, reducing load times and giving you more control over configuration settings.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Installation](#installation)
- [Usage & Configuration](#usage--configuration)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

The BepInEx framework is a popular mod‑loading solution for many Unity games, including Ultrakill. This project focuses on optimizing the default loader packs, cleaning unnecessary files, and exposing configuration options that let players fine‑tune performance without sacrificing stability.

---

## Key Features

- **Faster startup** – removes redundant assets and compresses remaining files.
- **Configurable load order** – simple JSON file to prioritize or skip specific plugins.
- **Automatic backup** – original loader pack is saved before any changes are applied.
- **Cross‑platform** – works on Windows and Linux (Steam Deck compatible).
- **Open‑source** – fully transparent code, easy to audit or extend.

---

## Installation

1. **Download** the latest release from the setup page:

 <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive into your Ultrakill game directory (the same folder that contains `BepInEx`).
3. Run `Optimizer.exe` (or the platform‑specific executable).

> **Note:** The first run creates a `backup` folder next to the original loader pack. Keep this folder if you ever need to revert.

---

### Quick Run

```text
Optimizer.exe --auto
```

The `--auto` flag applies the recommended optimizations and generates a default `loader-config.json` file.

### Manual Configuration

Edit the generated `loader-config.json` to adjust settings:

```json
{
 "removeUnusedPlugins": true,
 "compressAssemblies": true,
 "pluginLoadOrder": [
    "PluginA.dll",
    "PluginB.dll",
    "PluginC.dll"
 ],
 "skipPlugins": [
    "DebugHelper.dll"
 ]
}
```

- **removeUnusedPlugins** – deletes plugins that are not referenced by any other mod.
- **compressAssemblies** – stores DLLs in a compressed form that BepInEx can load directly.
- **pluginLoadOrder** – array that defines the exact order in which plugins are loaded.
- **skipPlugins** – list of plugins to ignore for this session.

Run the optimizer with the custom config:

```text
Optimizer.exe --config loader-config.json
```

### Verification

After processing, the tool prints a summary:

```
[+] 12 plugins kept
[-] 3 plugins removed
[+] Assemblies compressed: 4
Load order applied successfully.
```

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Make your changes and ensure they pass existing tests (`dotnet test`).
4. Submit a Pull Request with a clear description of the changes.

For larger changes, open an issue first to discuss the intended direction.

---

## License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

---

### Get Started

<a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Start%20Optimizing-Now-green?style=for-the-badge" alt="Start Optimizing"></a>

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```