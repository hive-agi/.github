# hive-agi

**Memory, tasks and teamwork for the coding agents you already use.**

[hive-mcp](https://github.com/hive-agi/hive-mcp) runs beside Claude Code, Codex CLI and
other MCP clients. It gives them a memory that outlives the session, a shared task board,
and a way to work together on one project without overwriting each other's files.

- **Remember.** Decisions, conventions and learnings are stored as typed entries, scoped by
  project, linked in a knowledge graph and searchable by meaning.
- **Plan.** Tasks live on a board that every session and every agent can read.
- **Work together.** Agents claim the files they change. A task waits while another agent
  holds its files.

## Start here

```bash
curl -fsSL https://hive-mcp.com/install.sh | sh
hive setup
```

You need Java 21, the Clojure CLI, Babashka and Docker. The
[quick start](https://github.com/hive-agi/hive-mcp#quick-start) has all the ways to install,
and the [wiki](https://github.com/hive-agi/hive-mcp/wiki) has the details.

## How it compares

hive-mcp does not replace the harness you type into. It adds what most of them do not have,
and it leaves the rest to them.

| | hive-mcp (free stack) | Claude Code | Codex CLI | OpenCode | Goose | Hermes Agent |
|---|---|---|---|---|---|---|
| **Own chat interface** | No | Yes | Yes | Yes | Yes | Yes |
| **Memory across sessions** | Database, scoped by project | Notes in files | Generated files, off by default | Instruction files you write | Files by category and tag | Two size-limited files, text search over past sessions |
| **Search memory by meaning** | Yes | - | - | - | - | With an external provider |
| **Knowledge graph** | Yes | - | - | - | - | With an external provider |
| **Shared task board** | Yes | Agent team task list, experimental | - | - | Todo list of a session | Yes |
| **File claims between agents** | Yes | - | - | - | - | - |
| **OS sandbox for commands** | With the [hive-agent](https://github.com/hive-agi/hive-agent) addon, off by default | Yes, off by default | Yes, on by default | - | - | Container backends, optional |
| **To run it** | Java, Babashka and Docker, next to a harness | One install | One install | One install | One install | One install |

A dash means that we found no such built-in feature in the tool's documentation. Checked on
2026-12-27. The [full table](https://github.com/hive-agi/hive-mcp#how-hive-mcp-compares) has
more rows, the sources, and the cases where you do not need hive.

## Main repositories

| Repository | What it is |
|---|---|
| [hive-mcp](https://github.com/hive-agi/hive-mcp) | The host: memory, knowledge graph, task board, agents |
| [bb-mcp](https://github.com/hive-agi/bb-mcp) | The small MCP server that your client starts |
| [hive-knowledge](https://github.com/hive-agi/hive-knowledge) | Patterns across memories, when to show which memory, and the guard over tool calls |
| [hive-carto](https://github.com/hive-agi/hive-carto) | Code as data: an index of a code base, structural search, and edits one form at a time |
| [hive-agent](https://github.com/hive-agi/hive-agent) | The loop that runs an agent on any model provider, with sandboxed tools |
| [hive-workflows](https://github.com/hive-agi/hive-workflows) | Workflows as data: a goal planner, and steps that can be teams of agents |
| [hive-guard](https://github.com/hive-agi/hive-guard) | One rule engine for agent tool calls, for Codex, Kimi, OpenCode and more |
| [hive-shape](https://github.com/hive-agi/hive-shape) | Source code as data: Clojure, and a tier each for [Bash](https://github.com/hive-agi/hive-shape-bash), [Crystal](https://github.com/hive-agi/hive-shape-crystal), [Dart](https://github.com/hive-agi/hive-shape-dart), [Elm](https://github.com/hive-agi/hive-shape-elm), [Go](https://github.com/hive-agi/hive-shape-go), [JavaScript and TypeScript](https://github.com/hive-agi/hive-shape-js), [Python](https://github.com/hive-agi/hive-shape-python), [Rust](https://github.com/hive-agi/hive-shape-rust) and [Zig](https://github.com/hive-agi/hive-shape-zig) |
| [hive-logic](https://github.com/hive-agi/hive-logic), [hive-cache](https://github.com/hive-agi/hive-cache), [hive-contracts](https://github.com/hive-agi/hive-contracts) | Datalog that keeps the origin of every fact, caching, and the contracts between the parts |
| [hive-addon](https://github.com/hive-agi/hive-addon) | The contract for writing your own addon |
| [hive-claude](https://github.com/hive-agi/hive-claude) | Claude Code as an agent backend |
| [hive-emacs](https://github.com/hive-agi/hive-emacs), [hive-tmux](https://github.com/hive-agi/hive-tmux) | Places where agents run and show their work |
| [hive-datahike](https://github.com/hive-agi/hive-datahike) | Storage for the knowledge graph |
| [propolis](https://github.com/hive-agi/propolis) | Agent protocols (A2A, ACP and more) as a Clojure library |

hive-mcp and many of its libraries are source-available under the MIT + No Capture License 1.1;
most addons are MIT. Some addons are closed source and paid; they are in the
[hive store](https://store.hive-mcp.com). The free stack works without them.

## How the addons connect

Addons build on other addons. These are the main lines:

```mermaid
graph LR
  hive-mcp([hive-mcp]) --> hive-knowledge
  hive-mcp --> hive-shape
  hive-mcp --> hive-olympus
  hive-knowledge --> hive-carto
  hive-knowledge --> hive-agent
  hive-shape --> tiers["9 language tiers"]
  hive-olympus --> panels["panels for Emacs, Vim, VS Code and more"]
```

The [whole graph](https://github.com/hive-agi/.github/blob/main/skills/hive-addons/references/graph.md)
has every addon, what it builds on, what builds on it, and where yours can plug in.

**For your agent.** The same map is an [agent skill](https://github.com/hive-agi/.github/tree/main/skills/hive-addons).
It works in Claude Code, Codex, OpenCode, Cursor and others, and it does not need hive:

```bash
npx skills add hive-agi/.github --skill hive-addons
```

[Website](https://hive-mcp.com) · [Documentation](https://github.com/hive-agi/hive-mcp/wiki) · [Issues](https://github.com/hive-agi/hive-mcp/issues)
