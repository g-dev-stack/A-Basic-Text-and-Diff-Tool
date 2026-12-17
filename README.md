<div align="center">
<!-- Warm Minimalist Header matching A Basic Text and Diff Tool UI -->
<br>

<h1>
  <img src="./assets/logo-header.svg" alt="A Basic Text and Diff Tool" height="64">
</h1>
<p>
  <strong>Fast, private, offline text cleaner, code formatter, regex tester &amp; diff tool right in your browser, with no uploads, no accounts, no paywalls, and no ads.</strong>
</p>
<!-- Aesthetic Status Badges matching the app's pill tags -->
<p>
  <img src="https://img.shields.io/badge/100%25_Offline-CSP_Locked-d9e8dc?style=for-the-badge&labelColor=e8f2ea&color=2d5a3c" alt="100% Offline CSP Locked">
  <img src="https://img.shields.io/badge/Zero_Telemetry-RAM_Only-dce5ef?style=for-the-badge&labelColor=edf2f7&color=3f5b78" alt="Zero Telemetry RAM Only">
  <img src="https://img.shields.io/badge/Single_HTML-No_Install-eceae4?style=for-the-badge&labelColor=f5f4f0&color=4a4843" alt="Single HTML File">
</p>
<br>

<!-- Primary Action Button matching A Basic Text and Diff Tool's slate-blue accent CTA -->
<a href="./a-basic-text-and-diff-tool.html">
  <img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F_Download_A_Basic_Text_and_Diff_Tool-5a7899?style=for-the-badge&logoColor=white" alt="Download A Basic Text and Diff Tool" height="42">
</a>
<p>
  <sub><em>(If clicking opens the code view on GitHub, click the <strong>Download raw file</strong> button on the right side to save it.)</em></sub>
</p>
<br>

</div>

---

## Features at a Glance

### 1. Clean, Format & Live Regex Editor

<p align="center">
  <img src="./assets/image_1.png" alt="A Basic Text and Diff Tool Clean and Format Interface" width="100%">
</p>

* **Live Find, Highlight & Replace:** Search with instant in-editor highlighting, **Match Case (`Aa`)**, **Whole Word (`\b`)**, and **Regex (`.*`)** support—including `$1` / `$2` capture groups, scope filtering (Entire Text vs. Selection/Line), and one-click **Delete / Keep Matching Lines**.
* **Case Converter & Line Cleaners:** Convert between `UPPERCASE`, `lowercase`, smart AP/Chicago **Title Case**, `Sentence case`, `camelCase`, `PascalCase`, `snake_case`, `SCREAMING_SNAKE`, `kebab-case`, and `dot.case`. Fix broken PDF line wraps, trim whitespace, remove blanks, deduplicate lines, sort (`A–Z`, `Z–A`, length, natural `1–10`), strip HTML/XML, unescape entities, and add line numbers, prefixes, or suffixes.
* **Optional Invisibles & Line Endings:** Nothing is forced on by default—independently toggle `· Spaces`, `→ Tabs`, `↵ Line Breaks`, or `ZW/NBSP` overlays whenever you want to inspect hidden issues. Convert **CRLF ↔ LF** (applied cleanly on Save/Copy), swap tabs/spaces, or strip zero-width Unicode and non-breaking spaces on demand.

<br>

### 2. Side-by-Side & Unified Diff Compare

<p align="center">
  <img src="./assets/image_2.png" alt="A Basic Text and Diff Tool Diff Compare Interface" width="100%">
</p>

* **Optimized Myers Diff Engine:** Compare text, configs, or JSON with **Line + Word**, **Line + Character**, or **Line Only** granularity in either **Side-by-Side** (scroll-synced) or **Unified Patch** layout. Prefix/suffix trimming, input debouncing, and a large-diff fallback guard keep the tab responsive even on big pastes.
* **Smart Ignore & Structural JSON Mode:** Toggle **Ignore Whitespace**, **Ignore Case**, **Ignore Blank Lines**, **Auto-Format JSON** (with inline invalid-JSON warnings), and **Collapse Unchanged** blocks.
* **Quick Navigation & Standard Exports:** Jump straight between changes (`↑ Prev` / `↓ Next`), swap panes in one click, copy clean merged text, or export a standard multi-hunk unified `.patch` file compatible with `git apply` and `patch`.

---

## Get Started

There is nothing to install and no sign-up required. Everything runs inside your web browser using your own computer's memory.

1. **Download the file** using the button above (it's a single lightweight `.html` file).
2. **Double-click the file** in your **Downloads** folder. It opens straight into Chrome, Edge, Safari, or Firefox.
3. **Paste, clean, compare, and close.** Drop in local text or code files (`.txt`, `.md`, `.json`, `.csv`, `.xml`, `.js`, `.py`, `.html`, `.log`, `.css`, `.ts`, `.yml`), copy or save your result, and click **Clear** or close the tab with zero trace left behind. You can even turn off your Wi-Fi and use it completely offline.

---

## What You Can Do

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Privacy &amp; Offline Architecture</h4>
      <ul>
        <li><strong>Strict CSP Lock:</strong> Enforces <code>default-src 'none'</code> in the HTML header so zero external network requests can ever be made.</li>
        <li><strong>Zero Storage:</strong> No <code>localStorage</code>, <code>sessionStorage</code>, cookies, accounts, or analytics—everything lives in volatile RAM.</li>
        <li><strong>Safe Local Undo/Redo:</strong> Scoped <code>Ctrl+Z</code> / <code>Ctrl+Y</code> shortcuts in the main editor with up to 100 RAM snapshots while keeping native undo inside Diff panes and inputs.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Code, Data &amp; Performance</h4>
      <ul>
        <li><strong>Built-In Formatters &amp; Encoders:</strong> Pretty-print, minify, and sort keys for <strong>JSON</strong> (with line/column syntax errors), format/minify <strong>XML/HTML</strong>, convert <strong>CSV → Markdown / JSON</strong>, and run UTF-8-safe <strong>Base64</strong> &amp; <strong>URL</strong> encode/decode.</li>
        <li><strong>Live Floating Metrics HUD:</strong> Real-time counts for characters, characters (no space), words, sentences, paragraphs, lines, reading time, matches, line ending (`LF` / `CRLF` / `Mixed`), and hidden Unicode chars.</li>
        <li><strong>Static Background &amp; Low-Power Mode:</strong> Zero background animations by default, plus a header Low-Power toggle to disable blur effects on older laptops.</li>
      </ul>
    </td>
  </tr>
</table>

* **Prose Wrap & Code Monospace Modes:** Switch between wrapped writing view and monospace code view with a cached line-number gutter (`Tab` inserts 2 spaces only in Code mode for clean keyboard accessibility).
* **Light & Dark Themes:** Warm daylight interface and obsidian dark mode built for long editing sessions.

---

## Supported Tools & Compatibility

| Category | Supported Options & Details | Notes |
| :--- | :--- | :--- |
| **Case Conversion** | `UPPER`, `lower`, Smart Title, Capitalize, Sentence, Inverse, Alternating, `camelCase`, `PascalCase`, `snake_case`, `SCREAMING_SNAKE`, `kebab-case`, `dot.case` | Instant transforms with full undo support. |
| **Text & Invisibles** | PDF Line Fixer, Trim, Collapse Spaces, Remove Blanks, Deduplicate, Sort, Line Numbers, Prefix/Suffix, Optional `·` / `→` / `↵` / `ZW/NBSP` overlays | Overlays are unchecked and off by default. |
| **Format & Convert** | JSON (2sp, 4sp, minify, sort keys), XML/HTML (quote/comment-aware pretty & minify), CSV → Markdown / JSON, Base64, URL | Validates JSON with exact line & column errors. |
| **Diff & Export** | Side-by-Side & Unified views, Line / Word / Character diffs, Ignore filters, `.patch` export | Standard multi-hunk unified diff output with 3 context lines. |

---

## License

**Copyright © 2026 Gokul K L. All Rights Reserved.**

A Basic Text and Diff Tool is **free for personal, non-commercial, offline use**. Commercial use, selling, rebranding, or re-launching it under another name or website is not permitted without written permission. See the [LICENSE](./LICENSE) file for full details.

<div align="center">
  <br>

  <code>Your text never leaves your device.</code>
</div>
