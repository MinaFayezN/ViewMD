# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.3] - 2026-12-01

### Fixed
- **Internal API Removal**: Removed `MermaidCodeFenceGeneratingProvider` and `PlantUmlCodeFenceGeneratingProvider` (`CodeFenceGeneratingProvider` / `fenceGeneratingProvider`), eliminating all 6 `@ApiStatus.Internal` usages flagged by JetBrains Marketplace Plugin Verifier.
- **Live PlantUML JCEF Bridge**: Replaced server-side `CodeFenceGeneratingProvider` with an off-thread `BrowserPipe` request/response bridge (`viewmd:puml:request` / `PUML_RESULT`), SVG XSS sanitization, client-side caching, trailing-edge `MutationObserver` debounce, and CSS cloaking to prevent flicker.
- **Standalone HTML Export**: Added server-side PlantUML `<pre><code class="language-plantuml|language-puml">` rendering after IDE artifact cleanup, with syntax-tag stripping, single-pass entity unescaping, and `.viewmd-diagram-error` fallback preservation.
- **Strict Plugin Verifier Gates**: Added `INTERNAL_API_USAGES`, `EXPERIMENTAL_API_USAGES`, and `DEPRECATED_API_USAGES` to `VerifyPluginTask.FailureLevel` in `build.gradle.kts`.

## [1.0.2] - 2026-11-29

### Fixed
- **Deprecated API Removal**: Replaced `BrowserUtil.browse(File)` with `BrowserUtil.browse(Path)` in `OpenInBrowserAction`, eliminating all scheduled-for-removal API warnings across IntelliJ 2026.2 and 2026.3+.
- **Plugin Metadata**: Updated supported Android Studio version label in `plugin.xml` to accurately reflect `2026.2+ (Rabbit 2 and newer)`.

## [1.0.1] - 2026-11-21

### Added
- **Android Studio JCEF Decoupling**: Declared `com.intellij.modules.jcef` as an optional dependency (`viewmd-jcef.xml`), allowing ViewMD to install and run cleanly on Android Studio builds lacking bundled JCEF (such as Rabbit 2).
- **Core Offline Diagrams in Non-JCEF Environments**: Mermaid and PlantUML diagram code fence generators remain active out-of-the-box regardless of whether the JCEF browser runtime is present.
- **Defensive API Reflection Guards**: Replaced experimental/internal JCEF panel calls (`getProject()`, `getBrowserPipe()`, `runJavaScript()`) with safe reflection fallbacks to guarantee cross-IDE forward compatibility across 2026.2 and 2026.3 EAP.

## [1.0.0] - 2026-11-15

### Added
- **Responsive Table Scrolling**: Horizontal overflow scroll container (`.viewmd-table-wrap`) preventing column text squeezing across multi-column tables.
- **Sticky Table Headers & Zebra Striping**: Column headers stay pinned at top of viewport during vertical scrolling; alternating row striping with configurable cell minimum width constraints (`colMinChars`, `colFirstMinChars`).
- **Table Action Toolbar**: Hover toolbar providing instant 1-click **Copy Markdown** (GFM) and **Copy TSV** (for spreadsheets) with transient clipboard feedback.
- **YAML Front Matter Cards**: Collapsible metadata cards with trigger badge chips, unindexed document warning tags, and error resilience.
- **100% Offline Mermaid Diagrams**: Bundled offline Mermaid.js v10.9 renderer supporting flowcharts, sequence diagrams, and class diagrams with strict CSP isolation.
- **In-Process PlantUML Renderer**: Pure Java Smetana engine with thread-safe synchronized LRU cache (bounded at 200 SVGs), requiring zero external Graphviz installation.
- **7-Stage Sanitization Pipeline**: Order-independent DOM sanitization stripping IDE command runner links, headless images, empty `src` attributes, and phantom `#` anchors during export and external preview.
- **Standalone Alert Badges**: Automatic replacement of internal relative `alertIcons/*.png` with standalone accessible emoji badges (`ℹ️`, `💡`, `❗`, `⚠️`, `🛑`).
- **Official Stitch Vector Icons**: Bundled 40×40 SVG icons (`pluginIcon.svg` and `pluginIcon_dark.svg`) matching JetBrains Marketplace design guidelines.
- **Custom CSS Engine & Diagnostics**: Settings panel resolving absolute, home tilde (`~`), and project-relative paths with real-time status reporting and live hot-reload via Virtual File System events.
- **Live IDE Theme Synchronization**: Seamless real-time theme adaptation matching Light, Dark, Darcula, and High Contrast schemes via `LafManagerListener`.
- **Standalone Document Export**: One-click "Open Preview in Browser" and "Export as HTML..." generating self-contained single-file HTML pages with inlined styles and scripts.
- **Automated Regression Suite**: 70 Kotlin unit & platform tests, 29 Playwright E2E browser tests, and 6-viewport visual torture tests guaranteeing zero layout blow-out.
- **License**: Released under the GNU General Public License v3.0 (GPLv3).
