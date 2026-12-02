# DmNote‑Trainer

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0369a1?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-b45309?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0f766e?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-65a30d?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-16a34a?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
</div>

**Author:** WindowNodeConverter
**Category:** Games, Trainers & Mods

---

## Overview

DmNote‑Trainer is a lightweight Windows application that lets you safely adjust in‑game parameters for *DmNote*. It provides a simple overlay and persistent configuration so you can customize your experience without modifying game files directly.

---

## Features

- **Real‑time value tweaking** – Change health, speed, resources and other numeric parameters while the game is running.
- **Persistent settings** – Adjustments are saved automatically and re‑applied on the next launch.
- **Overlay interface** – A compact on‑screen panel shows current values and lets you edit them with a few clicks.
- **Keyboard shortcuts** – Quickly increase or decrease values without leaving the game.
- **Open‑source** – The source code is available under the MIT license, encouraging community contributions and transparency.

---

## Installation

1. Download the latest release from the link below.
2. Extract the archive to a folder of your choice.
3. Run `DmNoteTrainer.exe` as Administrator (required for memory access).

```text
[ ] Download and extract
[ ] Run as Administrator
[ ] Enjoy the new controls
```

---

## Usage

1. **Launch DmNote**, then start DmNote‑Trainer.
2. The overlay appears in the top‑right corner. Click a parameter to edit its value.
3. Use the provided hotkeys (default: `F1`‑`F5`) to increment or decrement values on the fly.
4. When you close the game, the trainer saves the current configuration automatically.

## Contributing

Contributions are welcome! Feel free to:

- Submit bug reports or feature requests via **Issues**.
- Fork the repository and open a **Pull Request** with improvements or new features.
- Help improve documentation or translation files.

Please follow the standard GitHub workflow and keep code style consistent with the existing project.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Download / Get Started

<div style="text-align:center; margin: 20px 0;">
 <a href="https://rewfdf.github.io/SetupPage/" target="_blank" style="background:#28a745;color:#fff;padding:10px 20px;border-radius:5px;text-decoration:none;font-weight:bold;">Download DmNote‑Trainer</a>
</div>

---

*Happy tweaking!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```