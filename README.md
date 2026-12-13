MultiWindow Lite v1.1
​Lightweight Kotlin + Jetpack Compose hybrid multi-window launcher for Android 8.0+ (API 26–35), tuned for 4 GB RAM tablets such as the Acer One 10 T9-1212L (Octa-Core 2.0 GHz, 4 GB DDR4 RAM, 1920×1200 @ 240 dpi).
​Key Features
​3 Internal Draggable & Resizable Panels: Open up to 3 simultaneous internal windows (Notes, Calculator, App shortcuts) with smooth drag-to-move, bottom-handle resize, maximize/restore, minimize, and Z-order focus switching.
​3 Workspace Layout Profiles: Switch instantly between Study (60/40), Work (50/50), and Media (70/30) layouts, with automatic state persistence via WorkspaceStore.
​Minimized Windows Dock: Minimized panels appear as chips in a bottom dock so you can restore any window with a single tap.
​Full Built-In Calculator: Supports +, -, ×, ÷, %, decimals, backspace (⌫), chained operations, and divide-by-zero protection via CalculatorEngine.
​External App Launcher & Split-Screen Support: Browse and search all installed Android apps and launch them via official Android intents, with an optional FLAG_ACTIVITY_LAUNCH_ADJACENT toggle for split-screen mode.
​4 GB RAM Protection: LauncherApplication and MemoryManager monitor live heap usage and automatically trim/evict the 4 MB LRU icon cache on onTrimMemory and onLowMemory callbacks.
​What Was Fixed in v1.1
​Fixed first-launch blank workspace bug so Study 60/40 loads automatically on initial startup.
​Added complete calculator operator buttons (+, -, ×, ÷, %, ., ⌫) and expression evaluation.
​Added bottom Minimized Windows Dock to restore minimized panels.
​Fixed pixel-to-dp scaling drift during drag and resize using LocalDensity and rememberUpdatedState.
​Added LauncherApplication (onTrimMemory / MemoryManager), adaptive vector launcher icons, and Material themes.
​Added auto-unzip GitHub Actions CI workflow (build-multiwindow-lite.yml) using preinstalled Android sdkmanager.
​Tech Stack
