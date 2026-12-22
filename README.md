# Force Dark Mode Exceptions 🕶🖥
**A performant userscript for Desktop to disable Chrome's "Auto Dark Mode" flag on specific sites.**

<img src="https://raw.githubusercontent.com/ancandi/Force-Dark-Mode-Exceptions/refs/heads/main/gui.png" width="100%"/>

<br>

## 📥 Installation
**[Download for Chrome / GreasyFork](https://github.com/ancandi/Force-Dark-Mode-Exceptions/raw/refs/heads/main/force-dark-mode-exceptions.user.js)** *(Optimized for Blink/Chromium engines)*

<br>

## 🛠️ How to Use
* **Install**: Add the script to your preferred manager (Tampermonkey, Violentmonkey, ScriptCat or Greasemonkey).
* **Live Toggling**: Use the following shortcuts to add/remove exceptions:
    * **`Alt + S`**: Toggle current **Site** (hostname).
    * **`Alt + D`**: Toggle current **Domain** (root).
* **Visual Confirmation**: A sleek HUD will appear at the top of the screen to confirm the status (S/D tabs) before automatically reloading the page.
* **Default Whitelist**: Pre-configured for high-traffic sites including:
> `GitHub, DuckDuckGo, YouTube, Reddit, Discord, Notion, ChatGPT, Claude, Vercel, StackOverflow, and more.`

<br>

## Key Features
* **Interactive HUD**: Real-time feedback via a custom Shadow DOM interface.
* **Hardware-Level Bypass**: Injects `color-scheme: only light !important` to signal the Chromium engine to abort forced color inversion on the GPU.
* **Shadow DOM Protection**: Automatically detects and injects styles into open Shadow Roots to prevent "Dark Mode Leakage" in complex web components.
* **Smart Whitelist Logic**: Intelligent parsing separates specific subdomains from top-level domains for added control.
* 
<br>

## 📜 Copyright
Personal use and modification are permitted. Repackaging, rebranding, or unauthorized publishing of this code is strictly forbidden. 

© Copyright 2026. All rights reserved.
