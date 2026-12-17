&lt;div align=&quot;center&quot;&gt;
&lt;!-- Warm Minimalist Header matching A Basic Text and Diff Tool UI --&gt;
<br>

&lt;h1&gt;
  &lt;img src=&quot;./assets/logo-header.svg&quot; alt=&quot;A Basic Text and Diff Tool&quot; height=&quot;64&quot;&gt;
&lt;/h1&gt;
&lt;p&gt;
  &lt;strong&gt;Fast, private, offline text cleaner, code formatter, regex tester &amp;amp; diff tool right in your browser, with no uploads, no accounts, no paywalls, and no ads.&lt;/strong&gt;
&lt;/p&gt;
&lt;!-- Aesthetic Status Badges matching the app&#39;s pill tags --&gt;
&lt;p&gt;
  &lt;img src=&quot;https://img.shields.io/badge/100%25_Offline-CSP_Locked-d9e8dc?style=for-the-badge&amp;labelColor=e8f2ea&amp;color=2d5a3c&quot; alt=&quot;100% Offline CSP Locked&quot;&gt;
  &lt;img src=&quot;https://img.shields.io/badge/Zero_Telemetry-RAM_Only-dce5ef?style=for-the-badge&amp;labelColor=edf2f7&amp;color=3f5b78&quot; alt=&quot;Zero Telemetry RAM Only&quot;&gt;
  &lt;img src=&quot;https://img.shields.io/badge/Single_HTML-No_Install-eceae4?style=for-the-badge&amp;labelColor=f5f4f0&amp;color=4a4843&quot; alt=&quot;Single HTML File&quot;&gt;
&lt;/p&gt;
<br>

&lt;!-- Primary Action Button matching A Basic Text and Diff Tool&#39;s slate-blue accent CTA --&gt;
&lt;a href=&quot;./a-basic-text-and-diff-tool.html&quot;&gt;
  &lt;img src=&quot;https://img.shields.io/badge/%E2%AC%87%EF%B8%8F_Download_A_Basic_Text_and_Diff_Tool-5a7899?style=for-the-badge&amp;logoColor=white&quot; alt=&quot;Download A Basic Text and Diff Tool&quot; height=&quot;42&quot;&gt;
&lt;/a&gt;
&lt;p&gt;
  &lt;sub&gt;&lt;em&gt;(If clicking opens the code view on GitHub, click the &lt;strong&gt;Download raw file&lt;/strong&gt; button on the right side to save it.)&lt;/em&gt;&lt;/sub&gt;
&lt;/p&gt;
<br>

&lt;/div&gt;

---

## Features at a Glance

### 1. Clean, Format &amp; Live Regex Editor

&lt;p align=&quot;center&quot;&gt;
  &lt;img src=&quot;./assets/image_1.png&quot; alt=&quot;A Basic Text and Diff Tool Clean and Format Interface&quot; width=&quot;100%&quot;&gt;
&lt;/p&gt;

* **Live Find, Highlight &amp; Replace:** Search with instant in-editor highlighting, **Match Case (`Aa`)**, **Whole Word (`\b`)**, and **Regex (`.*`)** support—including `$1` / `$2` capture groups, scope filtering (Entire Text vs. Selection/Line), and one-click **Delete / Keep Matching Lines**.
* **Case Converter &amp; Line Cleaners:** Convert between `UPPERCASE`, `lowercase`, smart AP/Chicago **Title Case**, `Sentence case`, `camelCase`, `PascalCase`, `snake_case`, `SCREAMING_SNAKE`, `kebab-case`, and `dot.case`. Fix broken PDF line wraps, trim whitespace, remove blanks, deduplicate lines, sort (`A–Z`, `Z–A`, length, natural `1–10`), strip HTML/XML, unescape entities, and add line numbers, prefixes, or suffixes.
* **Optional Invisibles &amp; Line Endings:** Nothing is forced on by default—independently toggle `· Spaces`, `→ Tabs`, `↵ Line Breaks`, or `ZW/NBSP` overlays whenever you want to inspect hidden issues. Convert **CRLF ↔ LF** (applied cleanly on Save/Copy), swap tabs/spaces, or strip zero-width Unicode and non-breaking spaces on demand.

<br>

### 2. Side-by-Side &amp; Unified Diff Compare

&lt;p align=&quot;center&quot;&gt;
  &lt;img src=&quot;./assets/image_2.png&quot; alt=&quot;A Basic Text and Diff Tool Diff Compare Interface&quot; width=&quot;100%&quot;&gt;
&lt;/p&gt;

* **Optimized Myers Diff Engine:** Compare text, configs, or JSON with **Line + Word**, **Line + Character**, or **Line Only** granularity in either **Side-by-Side** (scroll-synced) or **Unified Patch** layout. Prefix/suffix trimming, input debouncing, and a large-diff fallback guard keep the tab responsive even on big pastes.
* **Smart Ignore &amp; Structural JSON Mode:** Toggle **Ignore Whitespace**, **Ignore Case**, **Ignore Blank Lines**, **Auto-Format JSON** (with inline invalid-JSON warnings), and **Collapse Unchanged** blocks.
* **Quick Navigation &amp; Standard Exports:** Jump straight between changes (`↑ Prev` / `↓ Next`), swap panes in one click, copy clean merged text, or export a standard multi-hunk unified `.patch` file compatible with `git apply` and `patch`.

---

## Get Started

There is nothing to install and no sign-up required. Everything runs inside your web browser using your own computer's memory.

1. **Download the file** using the button above (it's a single lightweight `.html` file).
2. **Double-click the file** in your **Downloads** folder. It opens straight into Chrome, Edge, Safari, or Firefox.
3. **Paste, clean, compare, and close.** Drop in local text or code files (`.txt`, `.md`, `.json`, `.csv`, `.xml`, `.js`, `.py`, `.html`, `.log`, `.css`, `.ts`, `.yml`), copy or save your result, and click **Clear** or close the tab with zero trace left behind. You can even turn off your Wi-Fi and use it completely offline.

---

## What You Can Do

&lt;table&gt;
  &lt;tr&gt;
    &lt;td width=&quot;50%&quot; valign=&quot;top&quot;&gt;
      &lt;h4&gt;Privacy &amp;amp; Offline Architecture&lt;/h4&gt;
      &lt;ul&gt;
        &lt;li&gt;&lt;strong&gt;Strict CSP Lock:&lt;/strong&gt; Enforces &lt;code&gt;default-src &#39;none&#39;&lt;/code&gt; in the HTML header so zero external network requests can ever be made.&lt;/li&gt;
        &lt;li&gt;&lt;strong&gt;Zero Storage:&lt;/strong&gt; No &lt;code&gt;localStorage&lt;/code&gt;, &lt;code&gt;sessionStorage&lt;/code&gt;, cookies, accounts, or analytics—everything lives in volatile RAM.&lt;/li&gt;
        &lt;li&gt;&lt;strong&gt;Safe Local Undo/Redo:&lt;/strong&gt; Scoped &lt;code&gt;Ctrl+Z&lt;/code&gt; / &lt;code&gt;Ctrl+Y&lt;/code&gt; shortcuts in the main editor with up to 100 RAM snapshots while keeping native undo inside Diff panes and inputs.&lt;/li&gt;
      &lt;/ul&gt;
    &lt;/td&gt;
    &lt;td width=&quot;50%&quot; valign=&quot;top&quot;&gt;
      &lt;h4&gt;Code, Data &amp;amp; Performance&lt;/h4&gt;
      &lt;ul&gt;
        &lt;li&gt;&lt;strong&gt;Built-In Formatters &amp;amp; Encoders:&lt;/strong&gt; Pretty-print, minify, and sort keys for &lt;strong&gt;JSON&lt;/strong&gt; (with line/column syntax errors), format/minify &lt;strong&gt;XML/HTML&lt;/strong&gt;, convert &lt;strong&gt;CSV → Markdown / JSON&lt;/strong&gt;, and run UTF-8-safe &lt;strong&gt;Base64&lt;/strong&gt; &amp;amp; &lt;strong&gt;URL&lt;/strong&gt; encode/decode.&lt;/li&gt;
        &lt;li&gt;&lt;strong&gt;Live Floating Metrics HUD:&lt;/strong&gt; Real-time counts for characters, characters (no space), words, sentences, paragraphs, lines, reading time, matches, line ending (`LF` / `CRLF` / `Mixed`), and hidden Unicode chars.&lt;/li&gt;
        &lt;li&gt;&lt;strong&gt;Static Background &amp;amp; Low-Power Mode:&lt;/strong&gt; Zero background animations by default, plus a header Low-Power toggle to disable blur effects on older laptops.&lt;/li&gt;
      &lt;/ul&gt;
    &lt;/td&gt;
  &lt;/tr&gt;
&lt;/table&gt;

* **Prose Wrap &amp; Code Monospace Modes:** Switch between wrapped writing view and monospace code view with a cached line-number gutter (`Tab` inserts 2 spaces only in Code mode for clean keyboard accessibility).
* **Light &amp; Dark Themes:** Warm daylight interface and obsidian dark mode built for long editing sessions.

---

## Supported Tools &amp; Compatibility

| Category | Supported Options &amp; Details | Notes |
| :--- | :--- | :--- |
| **Case Conversion** | `UPPER`, `lower`, Smart Title, Capitalize, Sentence, Inverse, Alternating, `camelCase`, `PascalCase`, `snake_case`, `SCREAMING_SNAKE`, `kebab-case`, `dot.case` | Instant transforms with full undo support. |
| **Text &amp; Invisibles** | PDF Line Fixer, Trim, Collapse Spaces, Remove Blanks, Deduplicate, Sort, Line Numbers, Prefix/Suffix, Optional `·` / `→` / `↵` / `ZW/NBSP` overlays | Overlays are unchecked and off by default. |
| **Format &amp; Convert** | JSON (2sp, 4sp, minify, sort keys), XML/HTML (quote/comment-aware pretty &amp; minify), CSV → Markdown / JSON, Base64, URL | Validates JSON with exact line &amp; column errors. |
| **Diff &amp; Export** | Side-by-Side &amp; Unified views, Line / Word / Character diffs, Ignore filters, `.patch` export | Standard multi-hunk unified diff output with 3 context lines. |

---

## License

**Copyright © 2026 Gokul K L. All Rights Reserved.**

A Basic Text and Diff Tool is **free for personal, non-commercial, offline use**. Commercial use, selling, rebranding, or re-launching it under another name or website is not permitted without written permission. See the [LICENSE](https://www.google.com/search?q=.%2FLICENSE) file for full details.

&lt;div align=&quot;center&quot;&gt;
  <br>

  &lt;code&gt;Your text never leaves your device.&lt;/code&gt;
&lt;/div&gt;
