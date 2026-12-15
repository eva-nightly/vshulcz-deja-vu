# Architecture

Deja is a local session-memory system for coding agents. Harness-specific transcript readers normalize history into canonical session models; the index builds persistent search and derived-memory data; search and application services scope, rank, sanitize, and format results. The CLI, MCP server, and hook engine expose those services to people and agent runtimes. Policy, vault, redaction, atomic-file, and usage components provide cross-cutting access control, privacy, storage safety, and auditing. Extensions bridge the CLI and hooks into individual agent platforms. Static documentation and scripts support user guidance, generated assets, integrations, releases, and retrieval benchmarks.

## Modules

| module | summary | AI |
| --- | --- | --- |
| `internal/model` | Canonical session, message, compaction-context, and identity types shared across transcript ingestion and retrieval. | [AI] |
| `internal/sources` | Discovers and parses many agent transcript and database formats, normalizing them into model sessions. | [AI] |
| `internal/index` | Builds and maintains the persistent transcript index, derived metadata, caches, and retrieval primitives. | [AI] |
| `internal/query` | Normalizes search terms, expands multilingual and technical tokens, and applies project matching. | [AI] |
| `internal/prompt` | Extracts focused query terms from natural-language prompts and commands for search and auto-recall. | [AI] |
| `internal/search` | Ranks and filters indexed sessions, builds recall digests, and sanitizes excerpts for display or agent context. | [AI] |
| `internal/digest` | Extracts decisions and working state, then renders bounded summaries for compaction recovery, sharing, and handoffs. | [AI] |
| `internal/app` | Provides shared application contracts for project scope, search ladders, output budgets, and session views. | — |
| `internal/hookengine` | Normalizes agent hook events, coordinates sessions, deduplicates injections, and frames recalled history as untrusted input. | [AI] |
| `internal/harness` | Declaratively detects, probes, installs, and removes MCP, hook, skill, and managed-file integrations. | [AI] |
| `internal/policy` | Applies activation, client, project, origin, and ignore rules to memory access and egress. | [AI] |
| `internal/redact` | Redacts credentials and sensitive identifiers and sanitizes text for display and outbound sharing. | [AI] |
| `internal/usage` | Records access audits, served-context snapshots, compaction events, and memory reuse metrics. | [AI] |
| `internal/vault` | Encrypts index data, notes, and sidecars at rest and manages lock, unlock, and key handling. | [AI] |
| `internal/atomicfile` | Provides atomic publishing, advisory locks, and shared-permission-aware storage operations. | — |
| `cmd/deja` | The primary Go CLI and MCP server, coordinating indexing, retrieval, diagnostics, hooks, installation, and reporting. | [AI] |
| `extensions` | Agent-specific bridges that invoke deja CLI or hook operations and expose recall through hooks, tools, or UI. | — |
| `extensions/dsh` | DeepSeek Harness integration for recall tools, prompt context, search routes, and browser UI. | [AI] |
| `extensions/opencode` | OpenCode integration for prompt and tool context, compaction support, and model-callable memory tools. | [AI] |
| `extensions/openclaw` | OpenClaw integration for prompt enrichment, lifecycle hooks, compaction, and recall tools. | [AI] |
| `extensions/magpie` | Gateway hook that adds scoped, cached deja memory to outbound model prompts. | [AI] |
| `extensions/hermes` | Hermes memory provider exposing recall, fix, and blame tools through the deja CLI. | [AI] |
| `extensions/grok` | Grok integration for MCP proxying and lifecycle-hook dispatch. | [AI] |
| `extensions/kimi` | Kimi integration for MCP and lifecycle hooks, including prompt recall and compaction capture. | [AI] |
| `extensions/orca` | Orca worker integration for prompt and subagent recall, with collision-aware stand-down behavior. | [AI] |
| `extensions/pi` | Pi integration for session context, prompt recall, compaction-aware deduplication, and search commands. | [AI] |
| `extensions/raycast` | Raycast UI for searching, browsing, and resuming indexed agent sessions through the CLI. | — |
| `extensions/vscode` | VS Code status bar integration that polls deja status and offers quick actions. | — |
| `docs` | Static website and landing pages for product documentation and discovery. | [AI] |
| `docs/guide` | User and integration guides for agent memory, session management, and supported harnesses. | [AI] |
| `docs/registry` | Reference documentation for agent transcript formats, storage locations, and parsing behavior. | [AI] |
| `docs/assets` | Browser-side documentation enhancements such as navigation, copy controls, and reading progress. | — |
| `docs/card` | Browser-only SVG-to-PNG conversion tool for stats cards. | — |
| `docs/view` | Interactive demonstration of session browsing and recall audit trails. | [AI] |
| `docs/ru` | Russian-language landing page and user guides. | [AI] |
| `docs/zh` | Simplified Chinese landing page and user guides. | [AI] |
| `scripts` | Release, generation, integration-test, and benchmark tooling for the repository. | [AI] |
| `(root)` | Embeds repository changelog and DSH browser-client assets for use at build time. | — |

## Module dependencies

```mermaid
graph LR
  m1["internal/sources"] --> m0["internal/model"]
  m2["internal/index"] --> m1["internal/sources"]
  m2["internal/index"] --> m0["internal/model"]
  m2["internal/index"] --> m3["internal/query"]
  m5["internal/search"] --> m0["internal/model"]
  m5["internal/search"] --> m3["internal/query"]
  m5["internal/search"] --> m6["internal/digest"]
  m7["internal/app"] --> m5["internal/search"]
  m7["internal/app"] --> m0["internal/model"]
  m8["internal/hookengine"] --> m0["internal/model"]
  m9["internal/harness"] --> m15["cmd/deja"]
  m15["cmd/deja"] --> m2["internal/index"]
  m15["cmd/deja"] --> m5["internal/search"]
  m15["cmd/deja"] --> m7["internal/app"]
  m15["cmd/deja"] --> m8["internal/hookengine"]
  m15["cmd/deja"] --> m9["internal/harness"]
  m15["cmd/deja"] --> m10["internal/policy"]
  m15["cmd/deja"] --> m12["internal/usage"]
  m2["internal/index"] --> m14["internal/atomicfile"]
  m2["internal/index"] --> m13["internal/vault"]
  m12["internal/usage"] --> m13["internal/vault"]
  m17["extensions/dsh"] --> m15["cmd/deja"]
  m18["extensions/opencode"] --> m15["cmd/deja"]
  m19["extensions/openclaw"] --> m15["cmd/deja"]
  m20["extensions/magpie"] --> m15["cmd/deja"]
  m21["extensions/hermes"] --> m15["cmd/deja"]
  m22["extensions/grok"] --> m15["cmd/deja"]
  m23["extensions/kimi"] --> m15["cmd/deja"]
  m24["extensions/orca"] --> m15["cmd/deja"]
  m25["extensions/pi"] --> m15["cmd/deja"]
  m26["extensions/raycast"] --> m15["cmd/deja"]
  m27["extensions/vscode"] --> m15["cmd/deja"]
  m29["docs/guide"] --> m31["docs/assets"]
  m30["docs/registry"] --> m31["docs/assets"]
  m36["scripts"] --> m30["docs/registry"]
  m36["scripts"] --> m29["docs/guide"]
  m15["cmd/deja"] --> m37["(root)"]
```

_`[AI]` marks modules with AI/LLM touchpoints (prompt files, model API calls, agent logic)._
