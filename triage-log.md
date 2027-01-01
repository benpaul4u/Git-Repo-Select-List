# Triage log

Record of every candidate from `candidates.md` that was reviewed and rejected,
with a terse, neutral reason. Promoted repos are **not** listed here — they're
recorded implicitly by their entry in `README.md`.

| Repo | Date | Verdict | Reason |
|------|------|---------|--------|
| [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | 2026-08-15 | Rejected | App-level product; its editor stack (BlockSuite) promoted instead. |
| [pubkey/rxdb](https://github.com/pubkey/rxdb) | 2026-08-15 | Rejected | Local-first data-sync store, not a document-collab CRDT; revisit if a sync-store is needed. |
| [tinyplex/tinybase](https://github.com/tinyplex/tinybase) | 2026-08-15 | Rejected | Local-first data-sync store, not a document-collab CRDT; revisit if a sync-store is needed. |
| [electric-sql/electric](https://github.com/electric-sql/electric) | 2026-08-15 | Rejected | Local-first data-sync store, not a document-collab CRDT; revisit if a sync-store is needed. |
| [supabase/realtime](https://github.com/supabase/realtime) | 2026-08-15 | Rejected | Local-first data-sync store, not a document-collab CRDT; revisit if a sync-store is needed. |
| [amark/gun](https://github.com/amark/gun) | 2026-08-15 | Rejected | Decentralized graph protocol, different problem; license unclear. |
| [berty/berty](https://github.com/berty/berty) | 2026-08-15 | Rejected | P2P messenger, unrelated. |
| [shuchkin/simplexlsx](https://github.com/shuchkin/simplexlsx) | 2026-08-15 | Rejected | PHP, wrong stack. |
| [ispras/dedoc](https://github.com/ispras/dedoc) | 2026-08-15 | Rejected | Python doc-extraction service, different problem. |
| [harshankur/officeParser](https://github.com/harshankur/officeParser) | 2026-08-15 | Rejected | Multi-format parse-to-AST; overlaps existing xlsx picks, niche. |
| [catamphetamine/read-excel-file](https://github.com/catamphetamine/read-excel-file) | 2026-08-15 | Rejected | Read-only, subset of ExcelJS. |
| [antvis/G2Plot](https://github.com/antvis/G2Plot) | 2026-08-15 | Rejected | Superseded by AntV G2 v5. |
| [antvis/AVA](https://github.com/antvis/AVA) | 2026-08-15 | Rejected | AI-analytics framework, out of scope. |
| [zz85/space-radar](https://github.com/zz85/space-radar) | 2026-08-15 | Rejected | Desktop disk utility, irrelevant. |
| [n8n-io/n8n](https://github.com/n8n-io/n8n) | 2026-08-15 | Rejected | Operational tool/app unrelated to embeddable-editor pattern list. |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 2026-08-15 | Rejected | Operational tool/app unrelated to embeddable-editor pattern list. |
| [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) | 2026-08-15 | Rejected | Operational tool/app unrelated to embeddable-editor pattern list. |
| [Stirling-Tools/Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF) | 2026-08-15 | Rejected | Operational tool/app unrelated to embeddable-editor pattern list. |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 2026-08-15 | Rejected | Operational tool/app unrelated to embeddable-editor pattern list. |
| [usememos/memos](https://github.com/usememos/memos) | 2026-08-15 | Rejected | Operational tool/app unrelated to embeddable-editor pattern list. |
| [go-gitea/gitea](https://github.com/go-gitea/gitea) | 2026-08-15 | Rejected | Operational tool/app unrelated to embeddable-editor pattern list. |
| [appwrite/appwrite](https://github.com/appwrite/appwrite) | 2026-08-15 | Rejected | Operational tool/app unrelated to embeddable-editor pattern list. |
| [torvalds/linux](https://github.com/torvalds/linux) | 2026-08-15 | Rejected | OS kernel source tree; not a self-hosted app, Docker, or release-engineering pattern comparable to existing entries. |
| [liveblocks/liveblocks](https://github.com/liveblocks/liveblocks) | 2026-08-16 | Rejected | License recorded as unknown, not a clear OSI-approved license; also requires a proprietary hosted backend, unlike existing self-contained CRDT libraries. |
| [garden-co/classic-jazz](https://github.com/garden-co/classic-jazz) | 2026-08-16 | Rejected | Local-first data-sync store, not a document-collab CRDT; revisit if a sync-store is needed. |
| [ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse) | 2026-08-16 | Rejected | Analytics database engine; not a self-hosted web app or release-engineering pattern comparable to existing entries. |
| [gogs/gogs](https://github.com/gogs/gogs) | 2026-08-16 | Rejected | Single-binary Go self-hosted service; the packaging pattern is already covered by ListMonk, redundant. |
| [y-crdt/y-crdt](https://github.com/y-crdt/y-crdt) | 2026-08-17 | Rejected | License reported as unknown, not a clear OSI-approved license; Rust CRDT ground already covered by Loro, Yjs-compatibility by Yjs itself. |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 2026-09-10 | Rejected | Self-hosted AI agent/automation framework, same niche as previously rejected n8n and open-webui; doesn't demonstrate a distinct self-hosting/Docker/release-engineering pattern beyond existing entries, and the category is already near its cap. |
| [geekplux/markvis](https://github.com/geekplux/markvis) | 2026-09-18 | Rejected | CLI tool that renders charts from markdown code fences, not an embeddable chart-rendering library or a new architectural model beyond ECharts/vega-lite/chart.js already in the category. |
| [y-crdt/y-crdt](https://github.com/y-crdt/y-crdt) | 2026-09-23 | Promoted (rejection reversed) | Earlier rejection was based on GitHub license auto-detection failing; the repo LICENSE file is plain MIT. Promoted to CRDT #3 as the official Rust port of Yjs. |
| [microsoft/FluidFramework](https://github.com/microsoft/FluidFramework) | 2026-09-23 | Removed (category cap) | CRDT category at cap after y-crdt promotion; weakest fit due to mandatory Fluid-service server coupling. |
| [pathwaycom/serviette](https://github.com/pathwaycom/serviette) | 2026-10-16 | Rejected | RAG/AI-pipeline template collection; not a self-hosting or release-engineering pattern beyond existing entries, and the category is already at its cap. |
| [The-Vibe-Company/megaparse](https://github.com/The-Vibe-Company/megaparse) | 2026-10-22 | Rejected | Python LLM-ingestion parser (PDF/Docx/PPTx to LLM-ready text); different problem and stack than the JS read/write xlsx/PDF libraries in the category, same niche as previously rejected dedoc. |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 2026-10-29 | Rejected | AGPL-3.0 self-hosted LLM gateway; operational AI app in the same niche as previously rejected open-webui and nanobot, no distinct self-hosting/release-engineering pattern beyond existing entries, and the category is already at its cap. |
| [britecharts/britecharts](https://github.com/britecharts/britecharts) | 2026-10-30 | Rejected | Apache-2.0 prebuilt chart components with JSON-config option; same niche as ECharts (broad chart coverage) and vega-lite (spec-driven charts), accessibility claim unverified, no distinct architectural model. |
| [mgcrea/node-xlsx](https://github.com/mgcrea/node-xlsx) | 2026-11-12 | Rejected | License recorded as unknown, not a clear OSI-approved license; xlsx parse/build overlaps existing ExcelJS pick. |
| [neondatabase/electric](https://github.com/neondatabase/electric) | 2026-11-12 | Rejected | Apparent successor/fork of previously rejected electric-sql/electric; local-first data-sync platform, not a document-collab CRDT, and the category is already at its cap. |
| [netdata/netdata](https://github.com/netdata/netdata) | 2026-11-19 | Rejected | GPL-3.0 observability/monitoring platform; operational tool in the same niche as previously rejected uptime-kuma, not a self-hosting/Docker/release-engineering pattern beyond existing entries, and the category is already at its cap. |
| [orbitdb/orbitdb](https://github.com/orbitdb/orbitdb) | 2026-11-30 | Rejected | MIT IPFS/libp2p-based P2P database; decentralized data-store protocol rather than a document-collab CRDT, same niche as previously rejected gun and the local-first data-sync stores, and the category is already at its cap. |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 2026-12-04 | Rejected | License recorded as unknown, not a clear OSI-approved license; AI agent platform, same niche as previously rejected n8n, nanobot and open-webui, no distinct self-hosting/release-engineering pattern beyond existing entries, and the category is already at its cap. |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 2026-12-19 | Rejected | License recorded as unknown, not a clear OSI-approved license; local AI model gateway/desktop app, same niche as previously rejected new-api, nanobot and open-webui, no distinct self-hosting/release-engineering pattern beyond existing entries, and the category is already at its cap. |
| [kartikwibowo/mackichan-scientific-workplace](https://github.com/kartikwibowo/mackichan-scientific-workplace) | 2026-12-27 | Rejected | License recorded as unknown, not a clear OSI-approved license; description reads as a packaged Windows distribution of a commercial editor, not an open-source engine or an embeddable architecture reference. |
| [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) | 2026-12-30 | Rejected | AGPL-3.0 app-level AI workspace built on other open-source editors; same niche as previously rejected AFFiNE, not a CRDT library or embeddable-editor architecture reference, and the category is already at its cap. |
| [amcharts/amcharts4](https://github.com/amcharts/amcharts4) | 2027-01-01 | Rejected | License recorded as unknown, not a clear OSI-approved license; general-purpose JS charting library in the same niche as ECharts, no distinct architectural model. |
