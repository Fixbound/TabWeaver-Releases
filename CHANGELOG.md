# Changelog

All notable changes to TabWeaver are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
semantic version numbers.

## [1.1.0] — 2026-12-27

**TabWeaver v1.1.0 Public Release.** Adds an Obsidian-style Graph Explorer with `#tag` nodes and interactive Forces/Physics controls, opt-in L1/L2 enrichment caching with live progress/cancel UX, a Thinking level selector for local reasoning models, managed topic groups/planner refinements, and full GitHub release artifacts (`LICENSE`, `PRIVACY.md`, Node 22 CI, and `npm run zip`).

### Added
- **Obsidian-Style Graph Explorer (`#tag` Nodes, Flat Group Hubs & Interactive Forces):** redesigned the Cytoscape.js + fCoSE graph into flat colored `chrome_group` constellation hubs (replacing overlapping compound boxes), added `#tag` node projections, singleton project filtering on large sessions (`>15` tabs), deterministic spiral seeding (`randomize: false`), progressive zoom-based label hierarchy, and an interactive **Display & Forces** popover so users can tune repulsion, link distance, and center gravity live.
- **Opt-In L1/L2 Enrichment Cache & Progress UX:** added on-demand L1/L2 page content indexing backed by a local enrichment cache, gated behind `optional_permissions: ["scripting"]` and `optional_host_permissions: ["http://*/*", "https://*/*"]` requested only when the user clicks **Index content (L1/L2)**, with a live progress bar, counter, and **Cancel** button.
- **Semantic Batching for AI Proposals:** batched large tab sessions semantically for local LLM group proposals and surfaced `E006` diagnostics cleanly.
- **Thinking Level & Output Token Controls:** added a **Thinking level** selector and optional max output tokens override in Settings for local reasoning models (Strata, Unsloth Desktop, Ollama).
- **Managed Topic Groups / Planner:** refined topic-aware grouping and managed topic group planning while keeping protected user groups intact.
- **GitHub Publication & Release Tooling:** added MIT + No Capture (`MITNC-1.1`) `LICENSE`, local-first `PRIVACY.md`, Node 22 `.github/workflows/ci.yml` running full typecheck/test/lint/audit/build gates, `"zip": "wxt zip"` script in `package.json`, showcase media, and updated `README.md`, `PROJECT_STATE.md`, `specs/release-plan.yaml`, and `docs/audit/V10_MANUAL_TEST_PLAN.md`.

### Fixed
- **Managed Group Origin Preservation (`PREEXISTING` Bug):** preserved non-preexisting origin (`llm` / `heuristic` / `user`) for TabWeaver-managed Chrome groups across `APPLY_PATCH` and subsequent `CAPTURE_SNAPSHOT` runs instead of reclassifying newly applied suggested groups as `PREEXISTING`.
- **Protected Extension Store Hosts:** skipped protected Chrome Web Store and Microsoft Edge Add-ons hosts during L1/L2 content fetching to prevent noisy permission/script errors.

### Notes
- `ProjectWorkspace` entity types, Zod schemas, and `idb` storage layer are complete; dedicated `ProjectWorkspace` UI is deferred to `v1.2`.

## [1.0.0] — 2026-12-19

**TabWeaver v1.0.0 Ready.** Consolidates Graph Explorer v2 (`cytoscape` + `cytoscape-fcose` with lazy-load), Hybrid RAG (`@orama/orama` + optional local `/v1/embeddings`), bounded Level 1/2 Source Enrichment (`@mozilla/readability` + `p-limit`), `ProjectWorkspace` + `js-yaml` runtime export + `idb` storage adapter, and a modernized **Tailwind CSS v4** Side Panel UI.

### Added
- **Graph Explorer v2 (Cytoscape.js + fCoSE):** replaced the SVG renderer with Canvas physics, Obsidian-style dark dot-grid, drag-and-drop position persistence, compound `chrome_group` boxes, floating toolbar (`Fit`, `Reset`, `Re-layout`, `Reset positions`, search), and dynamic `import()` lazy-loading (initial Side Panel JS reduced by ~65%).
- **Hybrid RAG (Orama + local embeddings):** wired `buildOramaSessionIndex` and `searchOramaSessionIndex` into `askTabs` (BM25 + fuzzy `tolerance: 1`, silent fallback from `/v1/embeddings`), keeping `BLOCKED` tabs strictly excluded at index time.
- **Bounded Source Enrichment (`v0.7.0`):** added `src/ask/enrichment.ts` (`@mozilla/readability` + Level 1 OG/meta + SHA-256 `contentHash`) integrated with `runBoundedEnrichmentQueue` (`p-limit(2)` global, 1 request at a time per domain, HTTP 429 detection, immediate buffer release).
- **Project Knowledge & Persistence (`v0.8.0`):** added `ProjectWorkspace` types/schemas/CRUD independent of `chromeGroupId`, moved `js-yaml` to runtime dependencies for exact YAML frontmatter round-trip, and added `KnowledgeIdbStore` (`idb`) with safe `v2 → v3` migration.
- **Modern UI (Tailwind CSS v4):** wired `@tailwindcss/vite`, expanded Lucide inline icon set, added dark glassmorphic surfaces, and preserved all 59 canonical IDs and 15/15 WCAG contrast checks.
- **Documentation:** added `ADR-022`, `ADR-023`, updated `README.md`, and added `docs/audit/V10_MANUAL_TEST_PLAN.md`.

### Fixed
- **AI Suggestions (`E006`):** added `max_tokens: 8192`, `reasoning_content` fallback, and `normalizeLLMProposalPayload()` in `src/llm/index.ts` so local reasoning models (Unsloth/Strata/Qwen) validate reliably without relaxing strict coverage or unknown/duplicate `tabId` checks.

## [0.6.0] — 2026-10-29

**Graph Explorer.** Adds a strictly read-only, derived visual graph view over the
active session, snapshots, draft, Chrome groups, GitHub projects, domains, and
Knowledge Library notes inside the Side Panel Companion.

**Status:** Documented as `PASS` in `docs/audit/V06_ACCEPTANCE.md` (37 test files,
563 tests, typecheck, lint, `build:unpacked`, and Playwright 18/18 viewport-view
overflow checks).

### Added

- `src/graph/` module: pure domain types (`domain/types.ts`), read-only session
  projection (`projection/project-session-graph.ts`), `O(N)` star-topology domain
  clustering for domains with ≥ 3 tabs (`projection/domain-clustering.ts`), safe
  `FOCUS_TAB` / closed-tab reference URL contract (`projection/tab-focus-contract.ts`),
  and decoupled `GraphVisualizationAdapter` with a pure TypeScript SVG renderer
  (`adapter/{types,svg-adapter,svg-layout}.ts`).
- Side panel: 4th segmented navigation tab `[Graph]` (`#tw-tab-graph` /
  `#tw-panel-graph`) with `role="tablist"` keyboard navigation, zoom/pan, node
  selection, inspector pane, and zero browser mutations.
- ADR-021 documenting the read-only projection and pure SVG adapter boundaries.
- Tests & fixtures: `graph-domain`, `graph-projection`, `graph-svg-adapter`,
  `fixtures-graph-60-tabs`, and adversarial clustering/lifecycle/UI suites.

## [0.5.2] — 2026-10-29

**Hotfix: Unsloth Desktop Compatibility & Available Models Discovery.**
- **LLM Transport:** Added `fetchAvailableModels` (`GET /v1/models`) supporting Bearer token authorization (`sk-unsloth-...`) and graceful fallback.
- **Ask My Tabs:** Updated `fetchStrataModelContext` in Ask My Tabs to pass `Authorization: Bearer <apiKey>` headers, fixing 401 Unauthorized errors on secured local endpoints.
- **Service Worker:** Added `FETCH_LLM_MODELS` command to `DashboardCommand` and `TabWeaverController`.
- **Side Panel Settings UI:** Added auto-detection of available models on opening settings, model selector dropdown (`#tw-select-model`), refresh button (`#tw-btn-fetch-models`), and preset buttons (`Unsloth (8888)` and `Strata (8080)`).
- **Badge Versioning:** Updated `formatVersionBadge()` in `src/ui/icons.ts` to display full version badge (`v0.5.2`).

## [0.5.0] — 2026-10-27

**Topic-Aware Grouping.** This release groups tabs by project and topic instead of
domain, with an explicit scope, a rule preview, per-tab evidence, and an optional
local LLM that only disambiguates what deterministic signals cannot classify.

**Status:** `PASS`. Every automated gate passes (23 test files, 309 tests, typecheck,
lint, and `build:unpacked`), and the manual Chrome + Strata protocol in
`docs/audit/V05_ACCEPTANCE.md` §5 (`V05-18`) was recorded as `PASS` on 2026-10-27.

This release also lands the previously uncommitted **v0.4 Knowledge Library**
additions (search, staleness, Markdown export, and their UI).

### Added

- `src/topic/` module: intent parser, GitHub `owner/repo` identity, hybrid
  deterministic classifier, LLM response validation, protected-group constraints,
  and pre-generation preview.
- `PREVIEW_TOPIC_INTENT` command: read-only scope and category/rule preview before
  an ambiguous request becomes a Proposal.
- Side panel: explicit scope selector (`active_window`, `selected_group`,
  `selected_tabs`), tab subset picker, category/rule preview with a confirmation
  step, rendered warnings, and per-tab evidence.
- Bounded local-LLM disambiguation: only ambiguous/unclassified PUBLIC tabs are
  sent, to a trusted local endpoint, with a timeout and deterministic fallback.
- v0.4 Knowledge Library: `export.ts` (reparsable YAML frontmatter and Markdown),
  `search.ts` (multi-field local search), and `staleness.ts` (live source checks).
- Tests: `topic-classifier`, `topic-intent`, `topic-github-identity`,
  `topic-controller-integration`, `topic-llm-bounds`, `knowledge-export`,
  `knowledge-search`, and `knowledge-staleness`.
- `docs/TabWeaver_Roadmap_v0.5-v0.8.md` and `docs/audit/V05_ACCEPTANCE.md`.
- ADR-020: deterministic-first topic grouping and the unchanged v0.3 permission
  surface. ADR-019 is restored to the ADR index.

### Changed

- `wxt.config.ts`: permissions are back to `tabs`, `tabGroups`, `storage`, and
  `sidePanel`; host permissions stay limited to `127.0.0.1` and `localhost`. The
  `scripting` permission and `<all_urls>` are removed.
- LLM-suggested categories are merged with the deterministic categories in
  `suggest_categories` mode instead of being discarded.
- `DEFAULT_CONFIG.context.outputReserveTokens` is `8192` again (ADR-019), so a
  reasoning model can finish its answer.
- `README.md`, `PROJECT_STATE.md`, `specs/release-plan.yaml`, `specs/state.yaml`,
  and `specs/execution-status.yaml` describe v0.5 and the current gate output.

### Fixed

- Protected preexisting groups now verify their **name** in addition to membership
  and color, in the proposal, after decisions, and before Apply.
- Test fixtures in `tests/unit/topic-classifier.test.ts` match the current
  `Snapshot`, `TabSnapshot`, and `DraftGroup` types.
- The tight-cap Ask budget test accounts for the 8192-token output reserve.
- The Markdown export test now reparses the YAML frontmatter with `js-yaml`.
- `local`/`locales` are no longer standalone topic keywords, so a `localhost`
  telemetry tab stays unclassified instead of joining "LLM y modelos locales".

### Security and privacy

- No page content is extracted in v0.5; the extension does not request host access
  to arbitrary sites.
- The local LLM never receives SENSITIVE or BLOCKED tabs and is not called when the
  endpoint is not a trusted local endpoint.
- LLM failures degrade to deterministic classification with a visible warning; they
  never mutate the Draft, and the model cannot emit `BrowserOperation`s.

### Known limitations

- On-demand page extraction is unavailable until a future ADR adds a user-granted
  host permission; ambiguous tabs may therefore remain unclassified.
- Scope is limited to the captured window, one selected Chrome group, or an
  explicit tab subset.

[0.5.0]: docs/audit/V05_ACCEPTANCE.md
