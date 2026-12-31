# Litematica-World-Bridge-
# 🔷 Litematica World Bridge (v1.83.10)

**Litematica World Bridge** is the free, offline browser companion tool for **Litematica Bedrock (Litematica BE)** — no installation, account, or internet connection required! Just download the HTML file and open it in Chrome, Edge, or Safari on **Android, iOS, or PC**.

> 📦 **Download World Bridge:** [Latest Release](https://github.com/modsofrengoku/Litematica-World-Bridge-/releases)  
> 🧱 **In-Game Add-On:** [Litematica BE on CurseForge](https://www.curseforge.com/minecraft-bedrock/addons/litematica-be) *(Minecraft Bedrock 1.26+ / 26.70)*

---

## ✨ What You Can Do With World Bridge

### 📂 Import Java & Bedrock Schematics
* Supports **`.litematic`**, **`.schem`**, **`.schematic`**, **`.nbt`**, and **`.mcstructure`** files.
* Also imports **LM2 / LM1 codes**, **Content Logs (`.txt`)**, **Chroma Card screenshots**, and **Vault `.json` backups**.

### 🧊 Interactive 3D Blueprint Viewer
* Inspect any build before bringing it into Minecraft with **Full Build**, **Layer View**, **Section View**, and **Full Screen** modes.
* Step through builds layer-by-layer (or multiple layers at a time) and check the automatic **Materials Breakdown**.

### 📐 Custom Section Sizes & Device Presets
* Split massive builds into smooth, lag-free sections using **Device Presets**:
  * **Auto (Smart)**
  * **Low-End (`16 × 16`)**
  * **Balanced (`32 × 32`)**
  * **High-End (`48 × 48`)**
  * **PC / Max (`64 × 64`)**
  * **Custom (`8–128` X × Z)**
* Tall builds automatically split vertically for smooth performance, and everything still exports as **one combined LM2 code**.

### 📋 Smart Paste Transfer & Floating Window Mode *(Usable on Servers!)*
* **Auto-Compressed Compact Mode:** Shrinks LM2 codes automatically for fewer pastes.
* **4 Quick Presets:** `20,000 (Phone)`, `65,536`, `131,072`, and `262,144 (Max)` — plus a built-in **Paste Limit Tester** so you can safely check what your keyboard and server handle.
* **Floating Window Mode:** Switches to a tiny, zero-scroll card with a one-tap **Copy & Next** button and progress bar:
  * **Android:** Open Chrome in **Pop-up View / Floating Window** right over Minecraft so you never have to switch screens back and forth!
  * **PC:** Tap **Pop Out** to float an always-on-top mini window over your game.

### 🖼️ Image to Pixel Art & Map Art Converter
* Drop or upload any **PNG, JPG, WEBP, or GIF** image to turn it straight into a ready-to-build Bedrock blueprint.
* Choose **Standing Wall (`X × Y`)** or **Flat Map Art (`X × Z`)** with quick presets (`32`, `64`, `96`, `128×128 1×1 Map`, `256×256 2×2 Map`) and custom sizes up to `256×256`.
* Includes **6 vanilla block palettes** (All Survival, Concrete + Wool + Terracotta, Concrete Only, Wool Only, Terracotta Only, Easy Survival), **Smooth Dithering**, **Skip Transparent Background**, **Brightness/Contrast** sliders, and a live block + materials preview.

### 🌍 Cross-World Vault & Sync (World A → World B)
* Save and organize all your builds in the **Cross-World Vault** (with search, world tags, and JSON backups).
* Export a ready-to-install **Synced `.mcaddon`** (containing both the v1.83.10 Behavior Pack + Resource Pack and all your checked blueprints) to move mega-builds between worlds in one tap.

---

## 🚀 How to Use

### 1. Open World Bridge
1. Go to **[Releases](https://github.com/modsofrengoku/Litematica-World-Bridge-/releases)** and download the latest `Litematica_World_Bridge` HTML file.
2. Open the downloaded `.html` file in your browser (**Chrome**, **Edge**, or **Safari**).

### 2. Import a Blueprint into Minecraft (No Pack Change — Works on Servers)
1. In World Bridge, open **Tab 2 (Import from World A)** and drop or choose your `.litematic`, `.schem`, `.schematic`, or `.mcstructure` file.
2. Select the blueprint in **Tab 1 (Cross-World Vault)** and scroll to **Paste Transfer**.
3. Pick your preset (`20,000 (Phone)` for Gboard, or up to `262,144 (Max)` on PC) and tap **Floating Window** (or **Copy**).
4. In Minecraft, run `/lm:menu` → **Import / Export → Paste Blueprint** and paste up to 5 parts in any order, then tap **Import**.

### 3. Float World Bridge Over Minecraft on Android
1. Tap **Floating Window** inside World Bridge.
2. Open your phone's **Recent Apps** screen, tap the **Chrome icon** at the top of the card, and select **Open in pop-up view / Floating window**.
3. Shrink the window into a corner over Minecraft and tap **Copy Part X & Next → Paste** until all parts are done!

### 4. Sync Mega-Builds Between Worlds (`.mcaddon` Export)
1. Check all the blueprints you want in **Tab 1 (Cross-World Vault)**.
2. Open **Tab 3 (Sync to World B)** and tap **Download Synced `.mcaddon`**.
3. Open the downloaded `.mcaddon` with Minecraft and activate both v1.83.10 packs in your world.
4. Run `/lm:menu` → **Blueprints** (or **Large Blueprints**) to load and save your vaulted builds.

---

## ⚙️ Compatibility
* Designed for **Litematica Bedrock v1.83.10** on **Minecraft Bedrock Edition 1.26+ (26.70)**.
* Works completely offline inside your browser — your blueprints stay on your device.

---

## 📜 Credits & License
* **HoloPrint** by **SuperLlama88888** and contributors ([GitHub](https://github.com/SuperLlama88888/holoprint)) — Block geometry adaptations used in Litematica Bedrock are licensed under **CC BY-NC-SA 4.0**.
* **Litematica** by **masa** ([CurseForge](https://www.curseforge.com/minecraft/mc-mods/litematica) | [Modrinth](https://modrinth.com/mod/litematica)) — Original inspiration for the schematic workflow.
