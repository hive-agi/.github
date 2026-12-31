---
name: hive-addons
description: The map of the hive addons for Clojure and AI agents (hive-mcp, hive-carto, hive-knowledge, hive-agent, hive-shape and about a hundred more). Shows what each addon does, which addon it builds on, which addons build on it, and where your own can plug in. Use when someone asks which hive addon does something, how hive addons connect, what an addon needs, how to extend one, or when you meet a hive-agi repository for the first time. Works in every harness; hive does not have to be installed.
---

# Hive addons

[hive-mcp](https://github.com/hive-agi/hive-mcp) is a host. Almost everything it does comes
from addons, and addons build on other addons. This skill holds the whole map.

| File | Use it for |
|---|---|
| [references/graph.md](references/graph.md) | Reading: a picture of the links, then tables of all addons, extension points and libraries |
| [references/graph.json](references/graph.json) | Queries: the same data |

## Answer a question

**Which addon does X?** Search the descriptions of the repositories and of the addons.

```bash
jq -r '(.repositories[] | {n: .name, t: .description}), (.addons[] | {n: .repo, t: .summary})
       | select(.t // "" | test("sandbox"; "i")) | "\(.n): \(.t)"' references/graph.json
```

**What does it need, and what builds on it?** `needs` holds addon ids. A closed addon can appear
there with dots (`hive.carto-flow`) and in the list with dashes (`hive-carto-flow`).

```bash
jq -r '.addons[] | select(.id == "hive.carto") | .needs[]' references/graph.json
jq -r '.addons[] | select(.needs | index("hive.shape")) | .repo' references/graph.json
```

**Where can I plug in my own part?** Every entry of `opens` is an extension point.

```bash
jq -r '.addons[] | .repo as $r | .opens[] | "\($r) \(.capability): \(.summary)"' references/graph.json
```

**Which repositories use a library?** Look in `.repositories[].uses`.

Then read the README of the repository, `https://github.com/hive-agi/<repo>`. The map says how
things connect; the README says how to use one.

## Check that the map is current

`date` in `graph.json` says when the map was made. For newer facts:

```bash
curl -s https://raw.githubusercontent.com/hive-agi/.github/main/skills/hive-addons/references/graph.json
curl -s https://clojars.org/api/artifacts/io.github.hive-agi/hive-carto   # latest version of one library
curl -s https://store.hive-mcp.com/api/catalog                            # what the store offers
```

## Public and closed

`"public": true` means that the source is on GitHub and the jar is free. Read the licence of each
repository: many use the MIT + No Capture License 1.1, which is source-available and not OSI open
source. `"public": false` means a closed addon; it needs a subscription to the
[hive store](https://store.hive-mcp.com). Say which of the two it is when you recommend one.

## Mount an addon

hive-mcp finds an addon on its classpath through `META-INF/hive-addons/*.edn`.

1. Put the coordinate into the `:launch` section of `~/.config/hive-mcp/config.edn`, together with
   the addons it needs:

   ```clojure
   {:launch {:deps {io.github.hive-agi/hive-knowledge {:mvn/version "<version>"}
                    io.github.hive-agi/hive-carto     {:mvn/version "<version>"}}}}
   ```

   When the file already has a `:launch` section, add to its `:deps`. A `local.deps.edn` in the
   hive-mcp folder is the old way, and it is ignored once `:launch :deps` is there.

2. Ask the person to restart hive-mcp. It is a shared process, and other sessions may use it.

## Write an addon

Start from [hive-addon](https://github.com/hive-agi/hive-addon), the contract. In the manifest,
name the addons you need in `:addon/dependencies`, and name the extension point you fill in
`:addon/capabilities`. That is what puts your addon into this map.
