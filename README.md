<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/tabweaver-mark-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/brand/tabweaver-mark-light.svg">
  <img alt="TabWeaver" src="assets/brand/tabweaver-mark-dark.svg" width="88">
</picture>

# TabWeaver

**Local-first Chrome / Chromium / Edge Manifest V3 Session Intelligence Engine & Side Panel Companion**

Organize hundreds of tabs, explore your session as an Obsidian-style interactive graph, ask questions with Hybrid RAG, and save durable notes — **without ever handing browser control to an LLM, sending external telemetry, or expanding install-time permissions.**

[![Latest Release](https://img.shields.io/github/v/release/Fixbound/TabWeaver-Releases?style=flat-square&color=3b82f6)](https://github.com/Fixbound/TabWeaver-Releases/releases/latest)
[![Manifest V3](https://img.shields.io/badge/Chrome%20%7C%20Edge-Manifest%20V3-10b981?style=flat-square)](#installation)
[![License: MITNC-1.1](https://img.shields.io/badge/license-MITNC--1.1-8b5cf6?style=flat-square)](LICENSE)
[![Privacy: Local-First](https://img.shields.io/badge/telemetry-zero%20external-06b6d4?style=flat-square)](PRIVACY.md)

[Download Latest Release](https://github.com/Fixbound/TabWeaver-Releases/releases/latest) · [Showcase Video](#showcase-video) · [Screenshots](#screenshots) · [Features](#features) · [Installation](#installation) · [Privacy](#local-first-privacy--safety)

</div>

---

## Showcase Video

<div align="center">

[![Watch TabWeaver v1.1.0 Showcase (1080p)](assets/media/showcase-poster.png)](https://github.com/Fixbound/TabWeaver-Releases/releases/download/v1.1.0/tabweaver-v1-showcase-1080p.mp4)

**[▶ Watch / Download `tabweaver-v1-showcase-1080p.mp4` (1080p)](https://github.com/Fixbound/TabWeaver-Releases/releases/download/v1.1.0/tabweaver-v1-showcase-1080p.mp4)**

</div>

---

## Screenshots

<table>
  <tr>
    <td align="center" width="25%">
      <img src="assets/screenshots/groups-tabs-400px.png" alt="Groups and Topic Planner" width="220" /><br />
      <strong>Groups & Topic Planner</strong><br />
      <sub>Reviewable proposals, protected groups & one-click Undo</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/graph-400px.png" alt="Obsidian-Style Graph Explorer" width="220" /><br />
      <strong>Graph Explorer</strong><br />
      <sub>Flat group hubs, <code>#tag</code> nodes & live fCoSE physics</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/ask-400px.png" alt="Ask My Tabs Hybrid RAG" width="220" /><br />
      <strong>Ask My Tabs</strong><br />
      <sub>Orama BM25 + local embeddings & opt-in L1/L2 cache</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/settings-400px.png" alt="Local AI Settings and Thinking Controls" width="220" /><br />
      <strong>Local AI & Thinking</strong><br />
      <sub>Strata / Unsloth / Ollama discovery & Thinking levels</sub>
    </td>
  </tr>
</table>

---

## Installation

1. Go to **[Releases](https://github.com/Fixbound/TabWeaver-Releases/releases/latest)** and download **`tabweaver-1.1.0-chrome.zip`**.
2. Unzip the archive into a local folder on your computer.
3. Open `chrome://extensions` (or `edge://extensions`) and enable **Developer mode**.
4. Click **Load unpacked** and select the unzipped folder.
5. Click the **TabWeaver** icon in your browser toolbar to open the Side Panel.

### Optional: Connect a Local AI Server

TabWeaver works 100% deterministically out of the box. To enable local AI topic disambiguation, smart grouping proposals, and RAG synthesis:

1. Start **Strata** (`http://127.0.0.1:8080/v1`), **Unsloth Desktop** (`http://127.0.0.1:8888/v1`), or **Ollama** (`http://127.0.0.1:11434/v1`).
2. Open **Settings** (gear icon) in the TabWeaver Side Panel, pick a preset, click **Fetch models**, and choose your **Thinking level** (`Auto / Off / Low / Medium / High`).

---

## Features

- **Organize + Undo & Managed Topic Planner (`[Groups]`):**
  Reviewable tab grouping pipeline with deterministic heuristics, semantic batching for local AI proposals, GitHub `owner/repo` identity detection, protected preexisting user groups, and one-click Undo.
- **Obsidian-Style Graph Explorer (`[Graph]`):**
  Interactive Cytoscape.js + fCoSE session graph with flat colored group constellation hubs, `#tag` nodes, domain hubs, scale-aware anti-overlap physics, progressive zoom labels (clear even at 240+ tabs), live **Display & Forces** sliders, and drag-and-drop position persistence.
- **Ask My Tabs (`[Ask]`):**
  Orama BM25 full-text search with typo tolerance and optional local `/v1/embeddings` hybrid retrieval, plus opt-in L1/L2 page content enrichment caching with live progress bar and cancel button.
- **Knowledge Library (`[Library]`):**
  Local durable notes with CRUD, tagging, search, staleness checks, exact YAML frontmatter Markdown export, and IndexedDB persistence.
- **Modern Side Panel UI:**
  Dark glassmorphic interface with WCAG AA/AAA contrast compliance, full keyboard navigation, and zero horizontal overflow across 320px, 400px, and 480px widths.

---

## Local-First Privacy & Safety

- **Minimal install-time permissions:** `tabs`, `tabGroups`, `storage`, `sidePanel`, `favicon`, with `host_permissions` restricted strictly to `http://127.0.0.1/*` and `http://localhost/*`.
- **Opt-in runtime permissions:** Page content indexing (`scripting` + `http://*/*` / `https://*/*`) is requested **only** when you explicitly click **Index content (L1/L2)**, and can be revoked anytime in `chrome://extensions`.
- **Zero external telemetry:** No cloud backend, no analytics, no tracking. See [PRIVACY.md](PRIVACY.md).
- **Human-in-the-loop:** No tab or group is ever modified without your explicit approval.

---

## Changelog & Feedback

- See [CHANGELOG.md](CHANGELOG.md) for the full release history.
- Found a bug or have a feature request? Open an [Issue](https://github.com/Fixbound/TabWeaver-Releases/issues).

---

## License

TabWeaver is licensed under the **MIT + No Capture License (`MITNC-1.1`)**. See [LICENSE](LICENSE) for details.
