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
| **OS sandbox for commands** | No, paid addon | Yes, off by default | Yes, on by default | - | - | Container backends, optional |
| **To run it** | Java, Babashka and Docker, next to a harness | One install | One install | One install | One install | One install |

A dash means that we found no such built-in feature in the tool's documentation. Checked on
2026-12-27. The [full table](https://github.com/hive-agi/hive-mcp#how-hive-mcp-compares) has
more rows, the sources, and the cases where you do not need hive.

## Main repositories

| Repository | What it is |
|---|---|
| [hive-mcp](https://github.com/hive-agi/hive-mcp) | The host: memory, knowledge graph, task board, agents |
| [bb-mcp](https://github.com/hive-agi/bb-mcp) | The small MCP server that your client starts |
| [hive-addon](https://github.com/hive-agi/hive-addon) | The contract for writing your own addon |
| [hive-claude](https://github.com/hive-agi/hive-claude) | Claude Code as an agent backend |
| [hive-emacs](https://github.com/hive-agi/hive-emacs), [hive-tmux](https://github.com/hive-agi/hive-tmux) | Places where agents run and show their work |
| [hive-datahike](https://github.com/hive-agi/hive-datahike) | Storage for the knowledge graph |
| [propolis](https://github.com/hive-agi/propolis) | Agent protocols (A2A, ACP and more) as a Clojure library |

hive-mcp and several of its libraries are source-available under the MIT + No Capture License 1.1;
most addons are MIT. Some addons are closed source and paid; they are in the
[hive store](https://store.hive-mcp.com). The free stack works without them.

[Website](https://hive-mcp.com) · [Documentation](https://github.com/hive-agi/hive-mcp/wiki) · [Issues](https://github.com/hive-agi/hive-mcp/issues)
