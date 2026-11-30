# Shadow of the Tomb Raider — Stereoscopic 3D Output Patch

A stereoscopic 3D patch for *Shadow of the Tomb Raider* that intercepts the game's internal Side-by-Side (SBS) 3D pipeline and adds native support for a wide range of 3D display formats.

## ✨ Features

* **Universal 3D Display Support:**
  * **Top & Bottom:** `tab`, `tab_reversed`
  * **Side-by-Side:** `sbs`, `sbs_reversed`
  * **Interlaced:** `interlaced`, `interlaced_reversed`
  * **Checkerboard:** `checkerboard`, `checkerboard_reversed`
  * **LeiaSR:** Native hardware support
* **DLSS Compatible:** Works seamlessly with NVIDIA DLSS enabled.
* **In-Game Overlay:** Adjust stereoscopic 3D settings on the fly via the built-in overlay menu.

## 📦 Installation

1. Download and extract the latest release archive.
2. Copy all extracted files directly into your main game installation directory (next to `SOTTR.exe` / `game.exe`).
3. *(Optional — LeiaSR Displays Only)* Copy `leiasr_shim.dll` into the same game directory, then select **output mode 7** in the overlay menu.

## 🎮 Usage

1. Enable stereoscopic 3D (SBS) in the game's display settings.
2. Launch the game and press **`Insert`** on your keyboard to open or close the in-game 3D overlay menu.
