# Privacy Policy — TabWeaver

**Effective date:** December 27, 2026  
**Applies to:** TabWeaver — Session Companion (Manifest V3 Browser Extension, v1.1.0)

TabWeaver is built **local-first**. Your browsing session, tab metadata, knowledge notes, and optional page excerpts stay on your device. TabWeaver operates no backend servers, collects no analytics, and transmits zero external telemetry.

---

## 1. Zero External Telemetry & Local-Only Operation

- **No cloud servers or tracking:** TabWeaver does not phone home, embed third-party analytics SDKs, or send crash reports or usage metrics to any remote server.
- **Local storage only:** Ephemeral session state (`S0` snapshot, `D` draft, `P` proposal, and undo transactions) is stored in `chrome.storage.session`. Configuration, graph visual positions, enrichment cache entries, and Knowledge Library notes are stored locally in `chrome.storage.local` and IndexedDB (`idb`) inside your browser profile.
- **Localhost-only AI endpoints:** All AI-assisted features (AI group proposals, topic disambiguation, Ask My Tabs completions, and optional `/v1/embeddings`) communicate **exclusively** with a local OpenAI-compatible server that you configure on `http://127.0.0.1/*` or `http://localhost/*` (such as Strata, Unsloth Desktop, or Ollama).

---

## 2. Browser Permissions

TabWeaver follows the principle of least privilege by splitting permissions into **minimal install-time permissions** and **opt-in runtime permissions**.

### Install-Time Permissions (Minimal)

Declared in `manifest.json` (`wxt.config.ts`) and required for core companion functionality:

| Permission | Purpose |
| --- | --- |
| `tabs` | Read open tab titles, URLs, and IDs to build snapshots, projections, and safe tab focus actions. |
| `tabGroups` | Read existing Chrome tab groups and apply user-approved grouping proposals or undo operations. |
| `storage` | Persist local settings, graph node positions, enrichment cache, and Knowledge Library data on-device. |
| `sidePanel` | Render the TabWeaver Side Panel Companion UI. |
| `favicon` | Display local tab favicons inside the companion UI and Graph Explorer. |
| `host_permissions`: `http://127.0.0.1/*`, `http://localhost/*` | Connect exclusively to your local LLM / embeddings server. |

### Opt-In Runtime Permissions (Requested Only on Explicit Action)

TabWeaver does **not** request broad website access or script injection at install time. Instead, it declares:

- `optional_permissions`: `["scripting"]`
- `optional_host_permissions`: `["http://*/*", "https://*/*"]`

These optional permissions are requested **only** when you explicitly click **Index content (L1/L2)** to enrich your local search/RAG index with page metadata, Open Graph tags, or rendered Readability excerpts (for example, on SPAs or documentation pages).

- If you never click **Index content (L1/L2)**, these permissions are never requested and TabWeaver remains strictly at Level 0 (tab titles and URLs only).
- You can cancel an in-progress indexing run at any time using the **Cancel** button.
- You can revoke optional host and scripting permissions at any time from `chrome://extensions` → **TabWeaver** → **Details**.

---

## 3. Strict Privacy Gate (`BLOCKED` & Internal Pages Exclusion)

TabWeaver enforces a privacy gate before any tab enters the Orama search index, local `/v1/embeddings`, L1/L2 enrichment queue, or any LLM prompt payload:

- **Internal browser pages** (`chrome://`, `edge://`, `about:`, `chrome-extension://`, and other restricted schemes) are strictly excluded.
- **Protected extension store hosts** (Chrome Web Store and Microsoft Edge Add-ons) are automatically skipped during L1/L2 content fetching.
- **`BLOCKED` and sensitive domains** are excluded at index time and are never forwarded to Orama, embeddings endpoints, or chat completions.
- **Bounded extraction:** When opt-in L1/L2 enrichment runs, concurrency is capped globally (`2`) and strictly serialized per domain (`1` request at a time), and raw HTML/DOM buffers are released immediately after excerpt extraction.

---

## 4. Human-in-the-Loop Guarantees

- **Read-only views:** Graph Explorer (`[Graph]`), Ask My Tabs (`[Ask]`), and Knowledge Library (`[Library]`) never mutate Chrome tabs or groups.
- **Closed tabs are never reopened:** Selecting a closed tab in Graph Explorer or Ask citations only offers **Copy URL**; TabWeaver never automatically reopens closed tabs.
- **Explicit approval before Apply:** No tabs are moved or grouped until you review the proposal/draft and click **Apply**, and every applied change supports one-click **Undo**.

---

## 5. Data Deletion & Control

All TabWeaver data resides locally in your browser profile:

- You can delete individual Knowledge Library notes, clear the L1/L2 enrichment cache, or reset graph positions directly from the Side Panel.
- Uninstalling the extension removes all locally stored extension data from Chrome.

---

## 6. Contact

For privacy questions or security reports, please open an issue in the TabWeaver GitHub repository.
