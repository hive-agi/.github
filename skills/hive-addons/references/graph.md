# How the hive addons connect

Generated on 2026-12-31 from the manifest of every addon and the `deps.edn` of every
public repository. The same data for a program: [graph.json](graph.json).

## Addons that build on other addons

An arrow goes from an addon to one that needs it. A dashed box is a closed addon from the
[hive store](https://store.hive-mcp.com). An addon that is not in this picture needs only hive-mcp.

```mermaid
graph LR
  hive-mcp([hive-mcp])
  hive-mcp --> hive-deepseek
  hive-mcp --> hive-emacs
  hive-mcp --> hive-ingestor
  hive-mcp --> hive-knowledge
  hive-mcp --> hive-olympus
  hive-mcp --> hive-repl
  hive-mcp --> hive-shape
  hive-mcp --> hive-universe
  hive-mcp --> hive-vim
  hive-mcp --> hive-vscode
  hive-carto --> hive-carto-flow
  hive-carto-flow --> hive-carto-flow-deepseek
  hive-carto-flow --> hive-carto-flow-emacs
  hive-carto-flow --> hive-carto-flow-nvim
  hive-carto-flow --> hive-carto-flow-olympus
  hive-carto-flow --> hive-carto-flow-tmux
  hive-carto-flow --> hive-carto-flow-vim
  hive-carto-flow --> hive-carto-flow-vscode
  hive-deepseek --> hive-olympus-deepseek
  hive-emacs --> hive-olympus-emacs
  hive-ingestor --> hive-ingestor-rfc
  hive-ingestor --> hive-ingestor-web
  hive-ingestor --> hive-vtranslate
  hive-knowledge --> hive-agent
  hive-knowledge --> hive-carto
  hive-olympus --> hive-dirge
  hive-olympus --> hive-olympus-deepseek
  hive-olympus --> hive-olympus-emacs
  hive-olympus --> hive-olympus-universe
  hive-olympus --> hive-olympus-vim
  hive-olympus --> hive-olympus-vscode
  hive-olympus --> hive-repl-olympus
  hive-repl --> hive-repl-olympus
  hive-shape --> hive-shape-bash
  hive-shape --> hive-shape-dart
  hive-shape --> hive-shape-elm
  hive-shape --> hive-shape-go
  hive-shape --> hive-shape-js
  hive-shape --> hive-shape-python
  hive-shape --> hive-shape-rust
  hive-shape --> hive-shape-zig
  hive-universe --> hive-olympus-universe
  hive-vim --> hive-olympus-vim
  hive-vscode --> hive-olympus-vscode
  classDef closed stroke-dasharray: 5 5
  class hive-carto-flow,hive-carto-flow-deepseek,hive-carto-flow-emacs,hive-carto-flow-nvim,hive-carto-flow-olympus,hive-carto-flow-tmux,hive-carto-flow-vscode,hive-ingestor,hive-vtranslate,hive-universe closed
```

## What you can plug in

An extension point is a place where an addon takes parts from other addons, yours included.

| Addon | Extension point | What goes in | Filled by |
|---|---|---|---|
| [hive-ingestor](https://store.hive-mcp.com) (closed) | `sources` | A corpus the ingestor can pull documents from: its transport and its response shape. | [hive-vtranslate](https://store.hive-mcp.com) (closed), [hive-ingestor-web](https://github.com/hive-agi/hive-ingestor-web), [hive-ingestor-rfc](https://github.com/hive-agi/hive-ingestor-rfc), [hive-rss](https://github.com/hive-agi/hive-rss) |
| [hive-ingestor](https://store.hive-mcp.com) (closed) | `parser-rules` | A response shape claimed before the built-in parser chain sees it. | - |
| [hive-carto](https://github.com/hive-agi/hive-carto) | `type-dialects` | A type notation carto can read: how a contract, schema or annotation is spelled in some dialect. | - |
| [hive-carto](https://github.com/hive-agi/hive-carto) | `detectors` | A code smell carto can look for, run by key and reported as rows beside the built-in detectors. | - |
| [hive-knowledge](https://github.com/hive-agi/hive-knowledge) | `guard-projections` | How one harness projects a guard: a host joins the guard set by registering, never by editing a dispatch form. | - |
| [hive-knowledge](https://github.com/hive-agi/hive-knowledge) | `activation-rules` | A rule deciding when memory activates, installed with its own id and cooldown. | - |
| [hive-shape](https://github.com/hive-agi/hive-shape) | `shape/lang-tier` | One non-Clojure language tier: how hive-shape parses, renders, edits, verifies and (optionally) indexes source in a language it does not itself implement. | [hive-shape-bash](https://github.com/hive-agi/hive-shape-bash), [hive-shape-crystal](https://github.com/hive-agi/hive-shape-crystal), [hive-shape-dart](https://github.com/hive-agi/hive-shape-dart), [hive-shape-elm](https://github.com/hive-agi/hive-shape-elm), [hive-shape-go](https://github.com/hive-agi/hive-shape-go), [hive-shape-js](https://github.com/hive-agi/hive-shape-js), [hive-shape-python](https://github.com/hive-agi/hive-shape-python), [hive-shape-rust](https://github.com/hive-agi/hive-shape-rust), [hive-shape-zig](https://github.com/hive-agi/hive-shape-zig) |
| [hive-spi](https://github.com/hive-agi/hive-spi) | `shape/lang-tier` | One language tier: how a host parses, renders, edits, verifies and optionally indexes source in that language. | [hive-shape-bash](https://github.com/hive-agi/hive-shape-bash), [hive-shape-crystal](https://github.com/hive-agi/hive-shape-crystal), [hive-shape-dart](https://github.com/hive-agi/hive-shape-dart), [hive-shape-elm](https://github.com/hive-agi/hive-shape-elm), [hive-shape-go](https://github.com/hive-agi/hive-shape-go), [hive-shape-js](https://github.com/hive-agi/hive-shape-js), [hive-shape-python](https://github.com/hive-agi/hive-shape-python), [hive-shape-rust](https://github.com/hive-agi/hive-shape-rust), [hive-shape-zig](https://github.com/hive-agi/hive-shape-zig) |

## Public addons

| Repository | What it does | Builds on | Built on by | Addon ids |
|---|---|---|---|---|
| [autonomous](https://github.com/hive-agi/autonomous) | Make running apps agent-operable over MCP: an in-app registry of tools and resources (Clojure/ClojureScript, re-frame adapter) and a bridge (JVM, babashka, ClojureWasm) with sessions, scopes, leases and a ledger. Demo: https://autonomous.buddhilw.com | - | - | `autonomous` `hive.acceptance-replay-preview` |
| [basic-tools-mcp](https://github.com/hive-agi/basic-tools-mcp) | Standalone babashka MCP server wrapping clojure-mcp-light — delimiter repair, nREPL eval, cljfmt formatting as IAddon tools | - | - | `basic-tools.mcp` |
| [clj-kondo-mcp](https://github.com/hive-agi/clj-kondo-mcp) | Standalone MCP server for clj-kondo static analysis (Babashka + JVM) | - | - | `clj-kondo.mcp` |
| [hive-agent](https://github.com/hive-agi/hive-agent) | The agent loop runtime of hive-mcp: any model provider, headless, with sandboxed tools and per-run transcripts. | [hive-knowledge](https://github.com/hive-agi/hive-knowledge) | - | `hive.agent` |
| [hive-ansatz](https://github.com/hive-agi/hive-ansatz) | Prover-agnostic proof persistence for ansatz kernel environments: export/import/verify snapshots + proving idioms as data (hive-addon) | - | - | `hive.ansatz` |
| [hive-artcraft](https://github.com/hive-agi/hive-artcraft) | One hive IAddon exposing every ArtCraft crafting app (photocraft, vectorcraft, lightcraft, designcraft, pdfcraft, filmcraft, effectcraft, studio) under a single artcraft tool. | - | - | `hive.artcraft` |
| [hive-bambu](https://github.com/hive-agi/hive-bambu) | Bambu Lab IAddon for hive: BambuStudio slicer port (flatpak CLI, typed overrides, compare, export), printer ports behind a required PrintGate (AGPL-3.0-or-later) | - | - | `hive.bambu` |
| [hive-blender](https://github.com/hive-agi/hive-blender) | Blender IAddon for hive: add-on command catalog, bounded loopback socket transport, CodeGate, STL/GLB export | - | - | `hive.blender` |
| [hive-cabi](https://github.com/hive-agi/hive-cabi) | Load hive C ABI native programs into IAddons in-process: JVM Panama FFM + Node koffi (MIT) | - | - | `hive.cabi` |
| [hive-carto](https://github.com/hive-agi/hive-carto) | Code as data for Clojure: an index of a code base as a graph of forms, structural search, and edits one form at a time. An addon of hive-mcp. | [hive-knowledge](https://github.com/hive-agi/hive-knowledge) | [hive-carto-flow](https://store.hive-mcp.com) (closed) | `hive.carto` `hive.knowledge.cljel` `hive.knowledge.render` |
| [hive-carto-flow-vim](https://github.com/hive-agi/hive-carto-flow-vim) | Vim vessel extension of hive.carto-flow: the Carto Flow timeline in a Vim buffer over Vim JSON channels | [hive-carto-flow](https://store.hive-mcp.com) (closed) | - | `hive.carto-flow.vim` |
| [hive-chess](https://github.com/hive-agi/hive-chess) | A language model that talks about chess without making the chess up: a UCI engine calculates, a rules core checks, the model explains, on a live Nibbler board. MCP tool, Clojure. | - | - | `hive.chess` |
| [hive-chroma](https://github.com/hive-agi/hive-chroma) | Chroma vector database backend for hive-mcp, mounted as an IAddon (IMemoryStore + IVectorCollectionStore) | - | - | `hive.chroma` |
| [hive-claude](https://github.com/hive-agi/hive-claude) | Emacs Lisp bridge for hive-mcp via cljel — EPL-2.0 | - | - | `hive.claude` |
| [hive-cljs](https://github.com/hive-agi/hive-cljs) | ClojureScript development as a hive IAddon: shadow-cljs build status, cljs-eval, Playwright e2e scenarios and build→e2e watching | - | - | `hive.cljs` |
| [hive-compose](https://github.com/hive-agi/hive-compose) | docker compose profiles as a hive IAddon: start on demand, reap when idle | - | - | `hive.compose` |
| [hive-connectors](https://github.com/hive-agi/hive-connectors) | Protocol-based adapters for external service integrations with hive-mcp. First connector: Slack. | - | - | `hive.connectors` |
| [hive-deepseek](https://github.com/hive-agi/hive-deepseek) | DeepSeek Harness (dsh) as a hive vessel: hive-vessel ops rendered in dsh's sidebar, notices and file viewer | - | [hive-olympus-deepseek](https://github.com/hive-agi/hive-olympus-deepseek) | `hive.deepseek` |
| [hive-dirge](https://github.com/hive-agi/hive-dirge) | Hive side of the dirge integration: portable IAddons that dirge loads under clojurust (cljrs), plus the hive.dirge.host vessel target. Clojure/cljc, MIT. | [hive-olympus](https://github.com/hive-agi/hive-olympus) | - | `hive.dirge` `hive.dirge.economy` `hive.dirge.host` `hive.dirge.ling` `hive.dirge.probe` `hive.olympus.dirge` |
| [hive-dvergr](https://github.com/hive-agi/hive-dvergr) | hive-dvergr — hive ecosystem library | - | - | `hive.dvergr` |
| [hive-elm](https://github.com/hive-agi/hive-elm) | Elm build watcher as a hive IAddon | - | - | `hive.elm` |
| [hive-emacs](https://github.com/hive-agi/hive-emacs) | Emacs vessel addon for hive-mcp — IEditor, daemon management, CIDER/Magit/Projectile/Olympus integration | - | [hive-olympus-emacs](https://github.com/hive-agi/hive-olympus-emacs) | `hive.emacs` |
| [hive-fosfora](https://github.com/hive-agi/hive-fosfora) | Fosfora as a hive addon: live-code a running Fosfora over its web-remote WebSocket (MCP tool + REPL namespace) | - | - | `hive.fosfora` |
| [hive-fressian](https://github.com/hive-agi/hive-fressian) | Composable Fressian codec: handler-domain registry + envelope format, packaged as a library-kind hive-addon | - | - | `hive.fressian` |
| [hive-gimp](https://github.com/hive-agi/hive-gimp) | GIMP 3 as a hive addon: JVM socket client plus a native plug-in in Clojure on clojurust | - | - | `hive.gimp` |
| [hive-guard](https://github.com/hive-agi/hive-guard) | One guard engine for AI agent tool calls, with projections for Codex, Kimi, OpenCode, Antigravity and dirge. Rules are data. | - | - | `hive.guard.projections` |
| [hive-ingestor-rfc](https://github.com/hive-agi/hive-ingestor-rfc) | The IETF RFC series as a hive ingestion source, from a local rsync mirror, over hive-spi.ingest. | [hive-ingestor](https://store.hive-mcp.com) (closed) | - | `hive.ingestor.rfc` |
| [hive-ingestor-web](https://github.com/hive-agi/hive-ingestor-web) | Recursive web crawl as a hive ingestion source, over hive-spi.ingest. | [hive-ingestor](https://store.hive-mcp.com) (closed) | - | `hive.ingestor-web` |
| [hive-kdenlive](https://github.com/hive-agi/hive-kdenlive) | Kdenlive and MLT as a hive addon: headless timeline editing, melt rendering, scripting-fork HTTP, and a clojurust libmlt bridge | - | - | `hive.kdenlive` |
| [hive-knowledge](https://github.com/hive-agi/hive-knowledge) | The knowledge layer of hive-mcp: patterns across memories, when to show which memory, and the guard over agent tool calls. | - | [hive-agent](https://github.com/hive-agi/hive-agent), [hive-carto](https://github.com/hive-agi/hive-carto) | `hive.guard` `hive.knowledge` |
| [hive-milvus](https://github.com/hive-agi/hive-milvus) | Milvus vector database addon for hive-mcp (IMemoryStore + IAddon) | - | - | `hive.milvus` |
| [hive-olympus](https://github.com/hive-agi/hive-olympus) | Vessel-agnostic Olympus core: one canonical agent grid, projected into every hive-vessel harness as panels | - | [hive-dirge](https://github.com/hive-agi/hive-dirge), [hive-olympus-deepseek](https://github.com/hive-agi/hive-olympus-deepseek), [hive-olympus-emacs](https://github.com/hive-agi/hive-olympus-emacs), [hive-olympus-universe](https://github.com/hive-agi/hive-olympus-universe), [hive-olympus-vim](https://github.com/hive-agi/hive-olympus-vim), [hive-olympus-vscode](https://github.com/hive-agi/hive-olympus-vscode), [hive-repl-olympus](https://github.com/hive-agi/hive-repl-olympus) | `hive.olympus` |
| [hive-olympus-deepseek](https://github.com/hive-agi/hive-olympus-deepseek) | Olympus in the DeepSeek Harness: a manifest-only hive-olympus harness brick over hive.deepseek | [hive-deepseek](https://github.com/hive-agi/hive-deepseek), [hive-olympus](https://github.com/hive-agi/hive-olympus) | - | `hive.olympus.deepseek` |
| [hive-olympus-emacs](https://github.com/hive-agi/hive-olympus-emacs) | Olympus in Emacs: a manifest-only hive-olympus harness brick, elisp through hive.emacs's eval port | [hive-emacs](https://github.com/hive-agi/hive-emacs), [hive-olympus](https://github.com/hive-agi/hive-olympus) | - | `hive.olympus.emacs` `hive.olympus.emacs.input` |
| [hive-olympus-universe](https://github.com/hive-agi/hive-olympus-universe) | Olympus on the hive-universe canvas: a manifest-only hive-olympus harness brick, one utterance per tab | [hive-olympus](https://github.com/hive-agi/hive-olympus), [hive-universe](https://store.hive-mcp.com) (closed) | - | `hive.olympus.universe` |
| [hive-olympus-vim](https://github.com/hive-agi/hive-olympus-vim) | Olympus in Vim: a manifest-only hive-olympus harness brick over hive.vim | [hive-olympus](https://github.com/hive-agi/hive-olympus), [hive-vim](https://github.com/hive-agi/hive-vim) | - | `hive.olympus.vim` |
| [hive-olympus-vscode](https://github.com/hive-agi/hive-olympus-vscode) | Olympus in VS Code: a manifest-only hive-olympus harness brick over hive.vscode's vessel target | [hive-olympus](https://github.com/hive-agi/hive-olympus), [hive-vscode](https://github.com/hive-agi/hive-vscode) | - | `hive.olympus.vscode` |
| [hive-overarch](https://github.com/hive-agi/hive-overarch) | Architecture-as-data for the hive ecosystem: C4 model snapshots derived from code + monorepo facts, rendered via Overarch | - | - | `hive.overarch` |
| [hive-photocraft](https://github.com/hive-agi/hive-photocraft) | PhotoCraft IAddon for hive: command catalog, portable control codec, authenticated loopback control transport, C ABI | - | - | `hive.photocraft` |
| [hive-proximum](https://github.com/hive-agi/hive-proximum) | Temporal/bitemporal memory store for hive ecosystem (Datahike-backed IMemoryStore + IAddon) | - | - | `hive.proximum` |
| [hive-qdrant](https://github.com/hive-agi/hive-qdrant) | Qdrant vector store backend for hive ecosystem | - | - | `hive.qdrant` `hive.qdrant.kanban` |
| [hive-repl](https://github.com/hive-agi/hive-repl) | Vessel-agnostic nREPL pool as a hive IAddon: warm JVMs shared by agents, one session each, with vitals and a feed | - | [hive-repl-olympus](https://github.com/hive-agi/hive-repl-olympus) | `hive.repl` |
| [hive-repl-olympus](https://github.com/hive-agi/hive-repl-olympus) | hive-repl lens for Olympus: an agent's REPL sessions, JVMs and recent evals when it is focused | [hive-olympus](https://github.com/hive-agi/hive-olympus), [hive-repl](https://github.com/hive-agi/hive-repl) | - | `hive.repl.olympus` |
| [hive-rss](https://github.com/hive-agi/hive-rss) | RSS and Atom feeds as a hive addon: an in-addon scheduler polls feeds N times a day into hive memory or hive-ingestor | - | - | `hive.rss` |
| [hive-shape](https://github.com/hive-agi/hive-shape) | Clojure source as data: parse, navigate, edit and render forms with rewrite-clj, keeping comments and layout. | - | [hive-shape-bash](https://github.com/hive-agi/hive-shape-bash), [hive-shape-dart](https://github.com/hive-agi/hive-shape-dart), [hive-shape-elm](https://github.com/hive-agi/hive-shape-elm), [hive-shape-go](https://github.com/hive-agi/hive-shape-go), [hive-shape-js](https://github.com/hive-agi/hive-shape-js), [hive-shape-python](https://github.com/hive-agi/hive-shape-python), [hive-shape-rust](https://github.com/hive-agi/hive-shape-rust), [hive-shape-zig](https://github.com/hive-agi/hive-shape-zig) | `hive.shape` |
| [hive-shape-bash](https://github.com/hive-agi/hive-shape-bash) | Shell as data: a pure Clojure parser for POSIX sh and bash, and an analysis of what a command runs, reads, writes and leaves in the background. | [hive-shape](https://github.com/hive-agi/hive-shape) | - | `hive.shape.bash` |
| [hive-shape-crystal](https://github.com/hive-agi/hive-shape-crystal) | Crystal as data: a language tier for hive-shape, read by Crystal's own parser and verified by crystal tool format. | - | - | `hive.shape.crystal` |
| [hive-shape-dart](https://github.com/hive-agi/hive-shape-dart) | Dart as data: a form vocabulary, value objects and edits verified by dart format, for hive-shape. | [hive-shape](https://github.com/hive-agi/hive-shape) | - | `hive.shape.dart` |
| [hive-shape-elm](https://github.com/hive-agi/hive-shape-elm) | Elm as data: a form vocabulary, value objects and an elm-format-verified renderer for hive-shape. | [hive-shape](https://github.com/hive-agi/hive-shape) | - | `hive.shape.elm` |
| [hive-shape-go](https://github.com/hive-agi/hive-shape-go) | Go as data: a form vocabulary, value objects and a gofmt-verified renderer for hive-shape. | [hive-shape](https://github.com/hive-agi/hive-shape) | - | `hive.shape.go` |
| [hive-shape-js](https://github.com/hive-agi/hive-shape-js) | JavaScript and TypeScript as data: two language tiers for hive-shape. | [hive-shape](https://github.com/hive-agi/hive-shape) | - | `hive.shape.js` |
| [hive-shape-python](https://github.com/hive-agi/hive-shape-python) | Python as data: a form vocabulary and value objects for hive-shape. | [hive-shape](https://github.com/hive-agi/hive-shape) | - | `hive.shape.python` |
| [hive-shape-rust](https://github.com/hive-agi/hive-shape-rust) | Rust as data: a form vocabulary, value objects and a rustfmt-verified renderer for hive-shape. | [hive-shape](https://github.com/hive-agi/hive-shape) | - | `hive.shape.rust` |
| [hive-shape-zig](https://github.com/hive-agi/hive-shape-zig) | Zig as data: a form vocabulary, value objects and a zig-fmt-verified renderer for hive-shape. | [hive-shape](https://github.com/hive-agi/hive-shape) | - | `hive.shape.zig` |
| [hive-spi](https://github.com/hive-agi/hive-spi) | hive-spi — malli schema levers (registry, derive, gen, typed) for the hive ecosystem | - | - | `hive.shape.contracts` |
| [hive-tmux](https://github.com/hive-agi/hive-tmux) | tmux vessel addon for hive-mcp — spawn Claude CLI lings in tmux panes | - | - | `hive.tmux` |
| [hive-ttracking](https://github.com/hive-agi/hive-ttracking) | Time-tracking / benchmark / trace library for hive ecosystem. OCP-friendly call wrapping with spans, budgets, bench harness, protocol auto-instrumentation. Composes with hive-weave/hive-event/hive-dsl/hive-test. | - | - | `hive.ttracking` |
| [hive-vectorcraft](https://github.com/hive-agi/hive-vectorcraft) | hive IAddon for VectorCraft: extracted command catalog, portable control codec, live control-channel transport and a JSON C ABI over the headless engine | - | - | `hive.vectorcraft` |
| [hive-vim](https://github.com/hive-agi/hive-vim) | Vim vessel addon for hive: executes hive-vessel :vim-channel ops over Vim's JSON channel, plus a hive-spi editor port for :vim | - | [hive-olympus-vim](https://github.com/hive-agi/hive-olympus-vim) | `hive.vim` |
| [hive-vscode](https://github.com/hive-agi/hive-vscode) | VS Code as a hive vessel: hive-vessel :json ops as notifications, panels, files and terminals | - | [hive-olympus-vscode](https://github.com/hive-agi/hive-olympus-vscode) | `hive.vscode` |
| [hive-web-search](https://github.com/hive-agi/hive-web-search) | IAddon that fills basic-tools-mcp's web search port: merged providers, DuckDuckGo via libpython-clj | - | - | `hive.web-search` |
| [hive-workflows](https://github.com/hive-agi/hive-workflows) | Workflows as data for hive-mcp: a small algebra, a goal planner, and an engine whose steps can be teams of agents. | - | - | `hive.workflows.belt` `hive.workflows.engine` `hive.workflows.goal` `hive.workflows.progress` `hive.workflows.resources` `hive.workflows.saa` `hive.workflows.strategy` `hive.workflows.team` |
| [lsp-mcp](https://github.com/hive-agi/lsp-mcp) | Clojure LSP analysis MCP server — standalone babashka or JVM addon for hive-mcp | - | - | `lsp.mcp` |
| [propolis](https://github.com/hive-agi/propolis) | Clojure kernel for agentic protocol standards (A2A, ACP and more): pure cljc ports, lifecycle tables and conformance ids, plus codecs over the official SDKs. | - | - | `hive.a2a` |
| [scc-mcp](https://github.com/hive-agi/scc-mcp) | Standalone MCP server for scc code metrics | - | - | `scc.mcp` |

## Closed addons

| Addon | What it does | Builds on | Built on by |
|---|---|---|---|
| [hive-assay](https://store.hive-mcp.com) (closed) | Experiments over agent runs: state the success condition as data, sweep the factors you suspect, and answer "did that prompt actually help" with an interval instead of an impression. | - | - |
| [hive-candidate](https://store.hive-mcp.com) (closed) | Proof-carrying candidate search: seal, reproject and verify a change in an isolated overlay before anything is applied to the real world. | - | - |
| [hive-carto-flow](https://store.hive-mcp.com) (closed) | Carto's operations as a timeline: every structural edit observed, presented and replayable in an editor vessel. | [hive-carto](https://github.com/hive-agi/hive-carto) | [hive-carto-flow-deepseek](https://store.hive-mcp.com) (closed), [hive-carto-flow-emacs](https://store.hive-mcp.com) (closed), [hive-carto-flow-nvim](https://store.hive-mcp.com) (closed), [hive-carto-flow-olympus](https://store.hive-mcp.com) (closed), [hive-carto-flow-tmux](https://store.hive-mcp.com) (closed), [hive-carto-flow-vim](https://github.com/hive-agi/hive-carto-flow-vim), [hive-carto-flow-vscode](https://store.hive-mcp.com) (closed) |
| [hive-carto-flow-deepseek](https://store.hive-mcp.com) (closed) | Presents Carto Flow operations in a DeepSeek Harness sidebar. | [hive-carto-flow](https://store.hive-mcp.com) (closed) | - |
| [hive-carto-flow-emacs](https://store.hive-mcp.com) (closed) | Presents the Carto Flow timeline in an Emacs buffer. | [hive-carto-flow](https://store.hive-mcp.com) (closed) | - |
| [hive-carto-flow-nvim](https://store.hive-mcp.com) (closed) | Presents the Carto Flow timeline in a Neovim buffer over localhost msgpack-rpc. | [hive-carto-flow](https://store.hive-mcp.com) (closed) | - |
| [hive-carto-flow-olympus](https://store.hive-mcp.com) (closed) | Shows the Carto operations an agent ran inside an Olympus lens. | [hive-carto-flow](https://store.hive-mcp.com) (closed) | - |
| [hive-carto-flow-tmux](https://store.hive-mcp.com) (closed) | Presents Carto Flow operation frames in a tmux window. | [hive-carto-flow](https://store.hive-mcp.com) (closed) | - |
| [hive-carto-flow-vscode](https://store.hive-mcp.com) (closed) | Presents Carto Flow operation frames in VS Code through the hive-vessel bridge. | [hive-carto-flow](https://store.hive-mcp.com) (closed) | - |
| [hive-ccbench](https://store.hive-mcp.com) (closed) | Measures context compression in agent trials using hive-assay experiments. | - | - |
| [hive-claw](https://store.hive-mcp.com) (closed) | Connect Hive to configured IronClaw and OpenClaw agents, with OpenClaw Kubernetes management. | - | - |
| [hive-crawl](https://store.hive-mcp.com) (closed) | Documentation crawling for agents: dump a page, follow its links, search a whole docs site without leaving the tool surface. | - | - |
| [hive-creator](https://store.hive-mcp.com) (closed) | Produces finished media and platform copy from recipes, taste profiles and formats. | - | - |
| [hive-eca](https://store.hive-mcp.com) (closed) | Editor-Code-Assistant as a port: spawns the eca server and exposes its session, tools, events and editor surfaces to the host. | - | - |
| [hive-git](https://store.hive-mcp.com) (closed) | Scans and reaps branch and worktree debris behind an IGit port. | - | - |
| [hive-guard-shapes](https://store.hive-mcp.com) (closed) | Shell-shape predicates for the hive guard: rules match the parsed command, so quoting and sh -c nesting do not evade them. | - | - |
| [hive-ingestor](https://store.hive-mcp.com) (closed) | Documents become memory: PDF, Markdown and DOCX chunked, summarized, embedded and cross-connected, in the same store your agents already query. | - | [hive-ingestor-rfc](https://github.com/hive-agi/hive-ingestor-rfc), [hive-ingestor-web](https://github.com/hive-agi/hive-ingestor-web), [hive-vtranslate](https://store.hive-mcp.com) (closed) |
| [hive-k8s](https://store.hive-mcp.com) (closed) | Measures running Kubernetes targets with local tunnels and channel-stratified probes. | - | - |
| [hive-model-scout](https://store.hive-mcp.com) (closed) | Benchmarks private model candidates by role and plans updates to Hive's model defaults. | - | - |
| [hive-native](https://store.hive-mcp.com) (closed) | Builds and audits opacity-gated native kernels for JVM-free Clojure runtimes. | - | - |
| [hive-observability](https://store.hive-mcp.com) (closed) | Read-only queries for Prometheus, Loki, Grafana and Alertmanager. | - | - |
| [hive-prompt](https://store.hive-mcp.com) (closed) | Applied prompting techniques as a composite addon, with citations, evidence and token cost per technique. | - | - |
| [hive-publisher](https://store.hive-mcp.com) (closed) | Plans and publishes posts, videos, profile updates and ad campaigns to multiple platforms. | - | - |
| [hive-self-steer](https://store.hive-mcp.com) (closed) | The coordinator's self-steer cycle: sense context-token pressure and act on it before the window does. | - | - |
| [hive-universe](https://store.hive-mcp.com) (closed) | A self-hosting nREPL world for agentic inhabitants — boot it, spawn into it, and talk to what lives there. | - | [hive-olympus-universe](https://github.com/hive-agi/hive-olympus-universe) |
| [hive-vtranslate](https://store.hive-mcp.com) (closed) | Video into the knowledge graph: durable transcription and localization jobs that hand their timed transcript to the ingestor and stream results as they land. | [hive-ingestor](https://store.hive-mcp.com) (closed) | - |
| [vterm-mcp](https://store.hive-mcp.com) (closed) | A terminal backend on Emacs vterm buffers: spawn, dispatch, watch and kill a ling where you can see it. | - | - |

## Libraries

Public repositories that other public repositories use as a library.

| Library | What it is | Users | Used by |
|---|---|---|---|
| [basic-tools-mcp](https://github.com/hive-agi/basic-tools-mcp) | Standalone babashka MCP server wrapping clojure-mcp-light — delimiter repair, nREPL eval, cljfmt formatting as IAddon tools | 2 | hive-agent, hive-web-search |
| [clj-qdrant](https://github.com/hive-agi/clj-qdrant) | Clojure client for Qdrant vector database | 1 | hive-qdrant |
| [hive-addon](https://github.com/hive-agi/hive-addon) | Standalone IAddon contract — the addon/plugin abstraction as a leaf lib (DIP-load addons without depending on the host). Clojure/cljc, MIT. | 56 | basic-tools-mcp, clj-kondo-mcp, hive-agent, hive-ansatz, hive-artcraft, hive-bambu, hive-blender, hive-cabi, hive-carto, hive-carto-flow-vim, hive-chess, hive-chroma, hive-claude, hive-cljs, hive-compose, hive-connectors, hive-deepseek, hive-dirge, hive-dvergr, hive-elm, hive-emacs, hive-fosfora, hive-fressian, hive-gimp, hive-guard, hive-ingestor-rfc, hive-ingestor-web, hive-kdenlive, hive-knowledge, hive-mcp, hive-milvus, hive-olympus, hive-overarch, hive-photocraft, hive-proximum, hive-qdrant, hive-repl, hive-rss, hive-shape, hive-shape-bash, hive-shape-dart, hive-shape-elm, hive-shape-go, hive-shape-js, hive-shape-python, hive-shape-rust, hive-shape-zig, hive-tmux, hive-ttracking, hive-vectorcraft, hive-vim, hive-vscode, hive-web-search, hive-workflows, lsp-mcp, scc-mcp |
| [hive-ansatz](https://github.com/hive-agi/hive-ansatz) | Prover-agnostic proof persistence for ansatz kernel environments: export/import/verify snapshots + proving idioms as data (hive-addon) | 1 | cbc-todo-demo |
| [hive-cache](https://github.com/hive-agi/hive-cache) | Caching for Clojure: TTL and LRU, single-flight, event-driven invalidation and a heap-pressure governor behind one protocol. | 2 | hive-carto, hive-knowledge |
| [hive-contracts](https://github.com/hive-agi/hive-contracts) | The contracts between hive components: cljc ports and Malli schemas for roles, agents, workflows, storage and events, each with a Noop implementation. | 4 | hive-agent, hive-carto, hive-knowledge, hive-workflows |
| [hive-cppb](https://github.com/hive-agi/hive-cppb) | CPPB pattern macros (Collect → Promote → Pipeline → Boundary) for stratified data-enrichment workflows with railway-oriented Result threading | 3 | hive-carto, hive-knowledge, hive-milvus |
| [hive-datascript](https://github.com/hive-agi/hive-datascript) | DataScript (in-memory) implementation of the hive-spi swarm store ports: ISwarmRegistry, IClaimStore, ICriticalOps, ICoordination, ISwarmDb. | 1 | hive-agent |
| [hive-di](https://github.com/hive-agi/hive-di) | Declarative, typed, ADT-backed config resolution for Clojure | 16 | hive-agent, hive-carto, hive-cljs, hive-compose, hive-datascript, hive-emacs, hive-gimp, hive-knowledge, hive-mcp, hive-milvus, hive-proximum, hive-qdrant, hive-tmux, hive-workflows, lsp-mcp, milvus-clj |
| [hive-domain](https://github.com/hive-agi/hive-domain) | State the rules of your domain once, in a .proto file or in Clojure. Check them, prove safety, model-check liveness, and generate code that keeps them: Go, TypeScript, Elm, Python, Clojure. Correct by construction. | 1 | cbc-todo-demo |
| [hive-dsl](https://github.com/hive-agi/hive-dsl) | Result ADT + DSL macros for railway-oriented error handling in Clojure | 60 | basic-tools-mcp, bb-depsolve, hive-addon, hive-agent, hive-artcraft, hive-bambu, hive-blender, hive-cache, hive-carto, hive-carto-flow-vim, hive-chess, hive-chroma, hive-claude, hive-cljs, hive-compose, hive-contracts, hive-cppb, hive-datahike, hive-datalevin, hive-datascript, hive-di, hive-dirge, hive-domain, hive-dvergr, hive-elm, hive-emacs, hive-emacs-hagent, hive-event-protocols, hive-events, hive-events-protocols, hive-fosfora, hive-gimp, hive-html, hive-ingest-kit, hive-ingestor-rfc, hive-ingestor-web, hive-knowledge, hive-mcp, hive-milvus, hive-notify, hive-overarch, hive-photocraft, hive-providers, hive-proximum, hive-qdrant, hive-repl, hive-rss, hive-shape, hive-spi, hive-system, hive-tmux, hive-ttracking, hive-vectorcraft, hive-vessel, hive-vim, hive-weave, hive-web-search, hive-workflows, hive-yggdrasil-storage, lsp-mcp |
| [hive-events](https://github.com/hive-agi/hive-events) | Async event system for Clojure - re-frame patterns for JVM | 15 | hive-agent, hive-cache, hive-carto, hive-carto-flow-vim, hive-cljs, hive-event-protocols, hive-events-protocols, hive-hot, hive-knowledge, hive-mcp, hive-proximum, hive-system, hive-tmux, hive-ttracking, hive-workflows |
| [hive-guard](https://github.com/hive-agi/hive-guard) | One guard engine for AI agent tool calls, with projections for Codex, Kimi, OpenCode, Antigravity and dirge. Rules are data. | 1 | hive-knowledge |
| [hive-help](https://github.com/hive-agi/hive-help) | Shared Clojure helpers for actionable Hive error and help messages (ELM-style) | 13 | hive-addon, hive-artcraft, hive-bambu, hive-blender, hive-gimp, hive-hot, hive-kdenlive, hive-knowledge, hive-mcp, hive-milvus, hive-photocraft, hive-vectorcraft, lsp-mcp |
| [hive-hot](https://github.com/hive-agi/hive-hot) | Hot-reload module for Clojure - figwheel/shadow-cljs for backend | 1 | hive-mcp |
| [hive-html](https://github.com/hive-agi/hive-html) | An HTML page as text, headings, links and metadata. JDK only. | 3 | hive-ingest-kit, hive-ingestor-rfc, hive-ingestor-web |
| [hive-ingest-kit](https://github.com/hive-agi/hive-ingest-kit) | Shared helpers for hive-spi.ingest corpus providers: body->document, parse-profile rules, plaintext and RFC parsers. | 2 | hive-ingestor-rfc, hive-ingestor-web |
| [hive-license](https://github.com/hive-agi/hive-license) | Offline Ed25519 licence verification and license-locked sealing — the mechanism layer. MIT. | 1 | hive-carto |
| [hive-logic](https://github.com/hive-agi/hive-logic) | Datalog reasoning for Clojure: rules as data on core.logic, a fixpoint that computes the provenance of every derived fact, late-bound Datascript, Datalevin and Datahike stores. | 2 | hive-agent, hive-carto |
| [hive-notify](https://github.com/hive-agi/hive-notify) | Notification backends and fan-out for the hive fleet (desktop, sound, cli, widget) | 1 | hive-emacs |
| [hive-olympus](https://github.com/hive-agi/hive-olympus) | Vessel-agnostic Olympus core: one canonical agent grid, projected into every hive-vessel harness as panels | 7 | hive-dirge, hive-olympus-deepseek, hive-olympus-emacs, hive-olympus-universe, hive-olympus-vim, hive-olympus-vscode, hive-repl-olympus |
| [hive-photocraft](https://github.com/hive-agi/hive-photocraft) | PhotoCraft IAddon for hive: command catalog, portable control codec, authenticated loopback control transport, C ABI | 1 | hive-artcraft |
| [hive-providers](https://github.com/hive-agi/hive-providers) | Portable OAuth and OpenAI-compatible provider plumbing for Clojure dialects (cljc, MIT) | 1 | hive-agent |
| [hive-qdrant](https://github.com/hive-agi/hive-qdrant) | Qdrant vector store backend for hive ecosystem | 1 | hive-agent |
| [hive-repl](https://github.com/hive-agi/hive-repl) | Vessel-agnostic nREPL pool as a hive IAddon: warm JVMs shared by agents, one session each, with vitals and a feed | 1 | hive-repl-olympus |
| [hive-schemas](https://github.com/hive-agi/hive-schemas) | malli schema-driven test synthesis: property, mutation, contract, and differential (CIC-kernel) verification from a single schema | 13 | bb-depsolve, hive-ansatz, hive-artcraft, hive-bambu, hive-blender, hive-cljs, hive-dvergr, hive-emacs, hive-fressian, hive-gimp, hive-mcp, hive-photocraft, hive-vectorcraft |
| [hive-shape](https://github.com/hive-agi/hive-shape) | Clojure source as data: parse, navigate, edit and render forms with rewrite-clj, keeping comments and layout. | 10 | hive-carto, hive-knowledge, hive-shape-bash, hive-shape-dart, hive-shape-elm, hive-shape-go, hive-shape-js, hive-shape-python, hive-shape-rust, hive-shape-zig |
| [hive-spi](https://github.com/hive-agi/hive-spi) | hive-spi — malli schema levers (registry, derive, gen, typed) for the hive ecosystem | 37 | bb-depsolve, hive-agent, hive-cabi, hive-carto, hive-chroma, hive-claude, hive-contracts, hive-datahike, hive-datalevin, hive-datascript, hive-deepseek, hive-domain, hive-dvergr, hive-emacs, hive-gimp, hive-guard, hive-ingest-kit, hive-ingestor-rfc, hive-ingestor-web, hive-knowledge, hive-license, hive-logic, hive-mcp, hive-milvus, hive-notify, hive-olympus, hive-proximum, hive-qdrant, hive-recife, hive-repl, hive-rss, hive-schemas, hive-system, hive-vessel, hive-vim, hive-vscode, hive-workflows |
| [hive-system](https://github.com/hive-agi/hive-system) | IPathQuery, IShell, IFilesystem protocols for hive ecosystem | 10 | basic-tools-mcp, hive-agent, hive-carto, hive-compose, hive-connectors, hive-knowledge, hive-mcp, hive-overarch, hive-tmux, lsp-mcp |
| [hive-ttracking](https://github.com/hive-agi/hive-ttracking) | Time-tracking / benchmark / trace library for hive ecosystem. OCP-friendly call wrapping with spans, budgets, bench harness, protocol auto-instrumentation. Composes with hive-weave/hive-event/hive-dsl/hive-test. | 3 | hive-knowledge, hive-mcp, hive-milvus |
| [hive-vectorcraft](https://github.com/hive-agi/hive-vectorcraft) | hive IAddon for VectorCraft: extracted command catalog, portable control codec, live control-channel transport and a JSON C ABI over the headless engine | 1 | hive-artcraft |
| [hive-vessel](https://github.com/hive-agi/hive-vessel) | Vessel action contract for hive: addons emit ops, plain-data translators lower them to :ui/* primitives and per-vessel dialects (:elisp, :vim-channel, :json, :text), injected executors run them | 10 | hive-carto-flow-vim, hive-deepseek, hive-dirge, hive-emacs, hive-olympus, hive-olympus-emacs, hive-repl, hive-tmux, hive-vim, hive-vscode |
| [hive-weave](https://github.com/hive-agi/hive-weave) | Bounded, timed, safe execution primitives for Clojure — gate, bounded-pmap, deref-safe, timed-interceptor | 16 | basic-tools-mcp, bb-depsolve, hive-agent, hive-carto, hive-chroma, hive-cljs, hive-datahike, hive-emacs, hive-knowledge, hive-mcp, hive-milvus, hive-overarch, hive-shape, hive-system, hive-ttracking, lsp-mcp |
| [milvus-clj](https://github.com/hive-agi/milvus-clj) | Clojure client for Milvus vector database | 1 | hive-milvus |
| [propolis](https://github.com/hive-agi/propolis) | Clojure kernel for agentic protocol standards (A2A, ACP and more): pure cljc ports, lifecycle tables and conformance ids, plus codecs over the official SDKs. | 7 | autonomous, hive-addon, hive-agent, hive-chess, hive-dirge, hive-mcp, modex-bb |
