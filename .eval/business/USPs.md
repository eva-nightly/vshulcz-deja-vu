# Unique selling propositions

_Each USP is sourced to a business document (verbatim) and mapped to the components that deliver it._

## Local memory across coding-agent sessions

deja indexes coding-agent transcripts, including sessions from before installation, and lets agents retrieve them locally using BM25 without a model or embeddings.

- **Sources:**
  - `repository/antigravity-plugin/README.md`: "[deja](https://github.com/vshulcz/deja-vu) indexes the session transcripts fifty-five coding agents already write to disk, including sessions from before it was installed, and answers from them locally: BM25 over the transcripts, no model and no embeddings, credentials redacted as the index is built."
  - `repository/claude-plugin/README.md`: "[deja](https://github.com/vshulcz/deja-vu) indexes the session transcripts fifty-five coding agents already write to disk, including sessions from before it was installed, and answers from them locally: BM25 over the transcripts, no model and no embeddings, credentials redacted as the index is built."
  - `repository/codebuddy-plugin/README.md`: "[deja](https://github.com/vshulcz/deja-vu) indexes the session transcripts coding agents already write to disk, including sessions from before it was installed, and answers from them locally: BM25 over the transcripts, no model and no embeddings."
  - `repository/codex-plugin/README.md`: "[deja](https://github.com/vshulcz/deja-vu) indexes the session transcripts fifty-five coding agents already write to disk, including sessions from before it was installed, and answers from them locally: BM25 over the transcripts, no model and no embeddings, credentials redacted as the index is built."
  - `repository/cursor-plugin/README.md`: "deja indexes the session transcripts fifty-three coding agents already write to disk, including sessions from before it was installed, and answers from them locally: BM25 over the transcripts, no model and no embeddings, credentials redacted as the index is built."
- **Delivered by:**
  - `cmd/deja/hook_prompt.go::promptDigestBodyWithLeadAndOverflowShown`, matched on named by the model while reading the business documents
  - `cmd/deja/mcp_instructions.go::mcpInstructions`, matched on named by the model while reading the business documents

## Share project knowledge with teammates

Vetted project decisions and dead ends can be shared through git; entries are redacted on write, merge cleanly across parallel branches, and load for teammates who clone the repository.

- **Sources:**
  - `repository/antigravity-plugin/README.md`: "Share vetted project decisions and dead ends through git in `.deja/memory.jsonl` (`deja repo candidates`, `deja repo add <id>`)."
  - `repository/antigravity-plugin/README.md`: "Entries are redacted on write, stored sorted with `merge=union` so parallel branches merge cleanly, and loaded for any teammate who clones the repository (`{"activations":{"auto":{"repo":false}}}` in the trust policy keeps them out of hooks)."
  - `repository/claude-plugin/README.md`: "Share vetted project decisions and dead ends through git in `.deja/memory.jsonl` (`deja repo candidates`, `deja repo add <id>`)."
  - `repository/claude-plugin/README.md`: "Entries are redacted on write, stored sorted with `merge=union` so parallel branches merge cleanly, and loaded for any teammate who clones the repository (`{"activations":{"auto":{"repo":false}}}` in the trust policy keeps them out of hooks)."
  - `repository/codebuddy-plugin/README.md`: "Share vetted project decisions and dead ends through git in `.deja/memory.jsonl` (`deja repo candidates`, `deja repo add <id>`)."
  - `repository/codebuddy-plugin/README.md`: "Entries are redacted on write, stored sorted with `merge=union` so parallel branches merge cleanly, and loaded for any teammate who clones the repository (`{"activations":{"auto":{"repo":false}}}` in the trust policy keeps them out of hooks)."
  - `repository/codex-plugin/README.md`: "Share vetted project decisions and dead ends through git in `.deja/memory.jsonl` (`deja repo candidates`, `deja repo add <id>`)."
  - `repository/codex-plugin/README.md`: "Entries are redacted on write, stored sorted with `merge=union` so parallel branches merge cleanly, and loaded for any teammate who clones the repository (`{"activations":{"auto":{"repo":false}}}` in the trust policy keeps them out of hooks)."
  - `repository/cursor-plugin/README.md`: "Share vetted project decisions and dead ends through git in `.deja/memory.jsonl` (`deja repo candidates`, `deja repo add <id>`)."
  - `repository/cursor-plugin/README.md`: "Entries are redacted on write, stored sorted with `merge=union` so parallel branches merge cleanly, and loaded for any teammate who clones the repository (`{"activations":{"auto":{"repo":false}}}` in the trust policy keeps them out of hooks)."
- **Delivered by:** _no linked components_

## Transfer work between coding agents

A handoff can transfer the active session’s goal, decisions, touched files, passed checks, and open work to another coding agent.

- **Sources:**
  - `repository/antigravity-plugin/README.md`: "Run `deja handoff --to <agent>` (or use `handoff` via MCP) to transfer the active session's goal, decisions, touched files, passed checks, and open work into another coding agent."
  - `repository/claude-plugin/README.md`: "Run `deja handoff --to <agent>` (or use `handoff` via MCP) to transfer the active session's goal, decisions, touched files, passed checks, and open work into another coding agent."
  - `repository/codebuddy-plugin/README.md`: "Run `deja handoff --to <agent>` (or use `handoff` via MCP) to transfer the active session's goal, decisions, touched files, passed checks, and open work into another coding agent."
  - `repository/codex-plugin/README.md`: "Run `deja handoff --to <agent>` (or use `handoff` via MCP) to transfer the active session's goal, decisions, touched files, passed checks, and open work into another coding agent."
  - `repository/cursor-plugin/README.md`: "Run `deja handoff --to <agent>` (or use `handoff` via MCP) to transfer the active session's goal, decisions, touched files, passed checks, and open work into another coding agent."
- **Delivered by:** _no linked components_

## Reported retrieval and efficiency benchmarks

The plugin readmes report 97.2% R@5, 88.9% hit@1 on a 470-question cleaned set, 58% fewer tokens on repeated repository tasks, and 0.7 ms lookup across 53 coding agents.

- **Sources:**
  - `repository/antigravity-plugin/README.md`: "**97.2% R@5** on LongMemEval-S (**88.9% hit@1** on the 470-question cleaned set) | **58% fewer tokens** on repeated repo tasks | **13.6 s** to index 19,195 sessions / **0.7 ms** lookup across 53 coding agents"
  - `repository/claude-plugin/README.md`: "**97.2% R@5** on LongMemEval-S (**88.9% hit@1** on the 470-question cleaned set) | **58% fewer tokens** on repeated repo tasks | **13.6 s** to index 19,195 sessions / **0.7 ms** lookup across 53 coding agents"
  - `repository/codebuddy-plugin/README.md`: "**97.2% R@5** on LongMemEval-S (**88.9% hit@1** on the 470-question cleaned set) | **58% fewer tokens** on repeated repo tasks | **13.6 s** to index 19,195 sessions / **0.7 ms** lookup across 53 coding agents"
  - `repository/codex-plugin/README.md`: "**97.2% R@5** on LongMemEval-S (**88.9% hit@1** on the 470-question cleaned set) | **58% fewer tokens** on repeated repo tasks | **13.6 s** to index 19,195 sessions / **0.7 ms** lookup across 53 coding agents"
  - `repository/cursor-plugin/README.md`: "**97.2% R@5** on LongMemEval-S (**88.9% hit@1** on the 470-question cleaned set) | **58% fewer tokens** on repeated repo tasks | **13.6 s** to index 19,195 sessions / **0.7 ms** lookup across 53 coding agents"
- **Not in the sources:** The quotes do not say these figures are reported by plugin readmes.
- **Delivered by:** _no linked components_

## Local memory across coding agents

Indexes existing on-disk session stores, including sessions from before installation, and searches them locally with BM25 without a model or embeddings.

- **Sources:**
  - `repository/devin-plugin/README.md`: "A Devin plugin that gives the agent your own past sessions as memory: what you worked on before, in this project and others, from Devin CLI and from the other coding agents on the machine."
  - `repository/devin-plugin/README.md`: "[deja](https://github.com/vshulcz/deja-vu) indexes the session stores coding agents already write to disk, including sessions from before it was installed, and answers from them locally: BM25 over the transcripts, no model and no embeddings."
  - `repository/npm/README.md`: "<p align="center"><strong>Instant local memory for 55 coding agents — reads the session logs already on your disk.</strong></p>"
  - `repository/npm/README.md`: "Fifty-five coding agents — including Claude Code, Codex, Cursor, OpenClaw, Gemini CLI, opencode, Cline, Copilot CLI, Roo Code, Kilo Code, aider, Goose, Qwen Code, Kimi Code, Antigravity, Grok Build, pi, omp, DeepSeek Harness, Hermes, Kiro, Reasonix and Zed — already write every session to local files."
- **Delivered by:**
  - `internal/sources/deepseek.go::deepSeekLogs`, matched on name "seek" in deepSeekLogs; name "deep" in deepSeekLogs; name "log" in deepSeekLogs; +44 more
  - `internal/sources/deepseek.go::readDeepSeekLog`, matched on name "seek" in readDeepSeekLog; name "deep" in readDeepSeekLog; name "log" in readDeepSeekLog; +44 more
  - `cmd/deja/help_commands.go::groupAgents`, matched on named by the model while reading the business documents

## Session search and context tools

The MCP server can search past sessions, open a session digest, show sessions related to a file, and surface commands used to fix errors or run builds and tests.

- **Sources:**
  - `repository/devin-plugin/README.md`: "The `deja` MCP server: search past sessions, open one as a digest, see the sessions behind a file, the commands that fixed an error before, the real build and test commands this machine runs."
- **Delivered by:**
  - `cmd/deja/mcp_instructions.go::mcpInstructions`, matched on named by the model while reading the business documents

## Automatic context from prior work

Hooks can provide related-work digests and recall prior decisions or fixes at relevant points in an agent session.

- **Sources:**
  - `repository/devin-plugin/README.md`: "Hooks: a digest of recent related work at session start and after a compaction, recall on each prompt, the file or command's prior decision after a tool call, the fix that worked last time after a failed `exec`, and a marker when the session ends."
- **Delivered by:**
  - `cmd/deja/hook_prompt.go::promptDigestBodyWithLeadAndOverflowShown`, matched on named by the model while reading the business documents
  - `cmd/deja/hook_dejavu_line.go::promptHookLead`, matched on named by the model while reading the business documents
  - `cmd/deja/hook_context.go::sessionStartRuleMarker`, matched on named by the model while reading the business documents

## Share project memory with teammates

Vetted project decisions and dead ends can be shared through git; entries are redacted on write, merge cleanly across parallel branches, and load for teammates who clone the repository.

- **Sources:**
  - `repository/devin-plugin/README.md`: "Share vetted project decisions and dead ends through git in `.deja/memory.jsonl` (`deja repo candidates`, `deja repo add <id>`)."
  - `repository/devin-plugin/README.md`: "Entries are redacted on write, stored sorted with `merge=union` so parallel branches merge cleanly, and loaded for any teammate who clones the repository (`{"activations":{"auto":{"repo":false}}}` in the trust policy keeps them out of hooks)."
- **Delivered by:** _no linked components_

## Handoff between coding agents

Transfer an active session’s goal, decisions, touched files, passed checks, and open work to another coding agent.

- **Sources:**
  - `repository/devin-plugin/README.md`: "Run `deja handoff --to <agent>` (or use `handoff` via MCP) to transfer the active session's goal, decisions, touched files, passed checks, and open work into another coding agent."
- **Delivered by:** _no linked components_

## Documented retrieval and indexing performance

The README reports 97.2% R@5 on LongMemEval-S, 88.9% hit@1 on a 470-question cleaned set, 58% fewer tokens on repeated repository tasks, and indexing 19,195 sessions in 13.6 seconds.

- **Sources:**
  - `repository/devin-plugin/README.md`: "**97.2% R@5** on LongMemEval-S (**88.9% hit@1** on the 470-question cleaned set) | **58% fewer tokens** on repeated repo tasks | **13.6 s** to index 19,195 sessions / **0.7 ms** lookup across 53 coding agents"
- **Delivered by:** _no linked components_

## Search existing coding-agent history immediately

Existing transcripts from supported agents are searchable retroactively, without a background daemon or API keys.

- **Sources:**
  - `repository/docs/readme/README.de.md`: "Coding-Agenten speichern Transkripte bereits lokal in JSONL- und SQLite-Stores (`~/.claude`, `~/.codex`, Cursor `state.vscdb`, OpenCode, Gemini CLI, Hermes und die übrigen unterstützten Harnesses)."
  - `repository/docs/readme/README.de.md`: "**Funktioniert ab Tag eins rückwirkend.** Bestehende Transkripte aller [54 Agenten](#supported-harnesses) sind sofort durchsuchbar — ohne Hintergrund-Daemon und ohne API-Keys."
- **Delivered by:** _no linked components_

## Recover context after compaction

Captures active work before compaction and injects a bounded recovery package on the next turn.

- **Sources:**
  - `repository/docs/readme/README.de.md`: "**Überlebt `/compact` und Kontext-Resets.** Erfasst vor der Komprimierung laufende Aufgaben, getroffene Entscheidungen, Dateien und Prüfkommandos und injiziert im nächsten Zug ein begrenztes Recovery-Paket ([Details](../compaction.md))."
  - `repository/docs/readme/README.es.md`: "**Sobrevive a `/compact` y reinicios de contexto.** Extrae trabajo pendiente, decisiones tomadas, archivos tocados y comandos de verificación antes de compactar, e inyecta un paquete de recuperación acotado en el siguiente turno ([detalles](../compaction.md))."
  - `repository/docs/readme/README.fr.md`: "**Survit à `/compact` et aux réinitialisations de contexte.** Extrait tâches en cours, décisions prises, fichiers touchés et commandes de contrôle avant la compaction, puis injecte un paquet de reprise borné au tour suivant ([détails](../compaction.md))."
  - `repository/README.md`: "**Survives `/compact` and context resets.** Captures pre-compaction tasks, settled decisions, files, and verification commands and injects a bounded recovery packet on the next turn ([details](docs/compaction.md))."
- **Delivered by:**
  - `cmd/deja/hook_prompt.go::promptDigestBodyWithLeadAndOverflowShown`, matched on named by the model while reading the business documents
  - `docs/guide/after-compaction.html::DocsGuideAfterCompactionPage`, matched on named by the model while reading the business documents
  - `cmd/deja/hook_dejavu_line.go::promptHookLead`, matched on named by the model while reading the business documents

## Hand off work between agents

Transfers the goal, rules, touched files, passed checks, and open items between harnesses.

- **Sources:**
  - `repository/docs/readme/README.de.md`: "**Agent-übergreifender Handoff (`deja handoff`).** Überträgt Ziel, Regeln, berührte Dateien, bestandene Checks und offene Punkte zwischen Harnesses."
  - `repository/docs/readme/README.es.md`: "**Traspaso entre agentes (`deja handoff`).** Transfiere objetivo, reglas persistentes, archivos tocados, validaciones aprobadas y trabajo abierto de un cliente a otro."
  - `repository/docs/readme/README.fr.md`: "**Passage de relais entre agents (`deja handoff`).** Transmet objectif, règles durables, fichiers modifiés, vérifications réussies et tâches ouvertes d'un client à un autre."
  - `repository/docs/readme/README.ko.md`: "**에이전트 간 작업 인계(`deja handoff`).** 목표, 상시 규칙, 수정 파일, 통과한 검증, 미완료 작업을 다른 에이전트로 넘깁니다."
  - `repository/README.md`: "**Cross-agent handoff (`deja handoff`).** Transfers goal, standing constraints, touched files, passed checks, and open work between harnesses."
- **Delivered by:**
  - `internal/digest/compaction_rules.go::unwrapHandoffPrompt`, matched on named by the model while reading the business documents
  - `cmd/deja/mcp_instructions.go::mcpInstructions`, matched on named by the model while reading the business documents

## Sync session data across machines

Synchronizes encrypted session deltas, pinned notes, and tombstones over SSH.

- **Sources:**
  - `repository/docs/readme/README.de.md`: "**Verschlüsselter SSH-Sync zwischen Rechnern (`deja sync ssh`).** Synchronisiert verschlüsselte Session-Deltas, gepinnte Notizen und Tombstones per SSH zwischen Arbeitsplatz und Devbox."
  - `repository/docs/readme/README.es.md`: "**Sincronización SSH cifrada entre máquinas (`deja sync ssh`).** Intercambia deltas de sesiones cifradas, memorias fijadas y registros eliminados entre estaciones de trabajo y devboxes remotos."
- **Delivered by:** _no linked components_

## Restore and trace code changes

Supports restoring overwritten uncommitted edits and tracing commits or lines back to sessions.

- **Sources:**
  - `repository/docs/readme/README.de.md`: "**Code-Wiederherstellung & Zuordnung (`deja restore`, `deja blame`, `deja origin`).** Indiziert aufgezeichnete Edit-Spans, geöffnete Dateien und Befehle mit Exit-Code, um überschriebene uncommittete Änderungen zurückzuholen und Commits/Zeilen auf Sessions zurückzuführen."
- **Delivered by:** _no linked components_

## Share curated repository memory

Exports reviewed, redacted notes to a repository file designed for conflict-free Git merging.

- **Sources:**
  - `repository/docs/readme/README.de.md`: "**Geteilter Repository-Speicher.** `deja repo add` exportiert redigierte Notizen nach `.deja/memory.jsonl` mit `merge=union` für konfliktfreies Git-Merging ([Details](#memory-in-the-repository))."
  - `repository/docs/readme/README.de.md`: "Um geprüfte Projektentscheidungen und Sackgassen per Git im Team zu teilen, übernimm Kandidaten aus der lokalen Historie nach `.deja/memory.jsonl`:"
  - `repository/docs/readme/README.de.md`: "Einträge werden beim Schreiben redigiert (Treffer für Secrets werden abgewiesen), nach Inhalts-Hash sortiert gespeichert und mit `merge=union` in `.deja/.gitattributes` kombiniert."
  - `repository/README.md`: "**Team repository memory.** `deja repo add` exports redacted curated notes into `.deja/memory.jsonl` with `merge=union` git merge semantics ([details](#memory-in-the-repository))."
- **Delivered by:** _no linked components_

## Run locally without remote inference

Indexing and search run locally without remote inference.

- **Sources:**
  - `repository/docs/readme/README.de.md`: "Indizierung und Suche laufen vollständig lokal ohne Remote-Inferenz."
- **Delivered by:** _no linked components_

## Broad agent-session coverage

The transcript index covers full stores across 54 harnesses.

- **Sources:**
  - `repository/docs/readme/README.de.md`: "**deja-vu** (Transkript-Index) | Volle Stores über 54 Harnesses | Keine | Einzelne Go-Binary | `deja restore <path>`"
- **Delivered by:** _no linked components_

## Optional hybrid search

A configurable local or OpenAI-compatible embeddings endpoint can enable hybrid vector reranking over BM25.

- **Sources:**
  - `repository/docs/readme/README.de.md`: "Setze `DEJA_EMBED_URL` für `deja embed` auf ein lokales Ollama, LM Studio oder einen OpenAI-kompatiblen Embeddings-Endpunkt, um hybrides Vektor-Reranking über BM25 zu aktivieren."
- **Delivered by:**
  - `docs/guide/search.html::DocsGuideSearchPage`, matched on named by the model while reading the business documents

## Measured recall, token, and lookup performance

The README reports 88.9% hit@1 on a cleaned 470-question LongMemEval-S set, 71.9% hit@1 on LoCoMo, 58% fewer tokens on repeated repository tasks, and 0.7–0.8 ms in-process lookups.

- **Sources:**
  - `repository/docs/readme/README.de.md`: "88.9% hit@1 auf dem bereinigten LongMemEval-S-Set mit 470 Fragen (`88.2% hit@1`, `97.2% R@5` auf allen 500 Fragen), `71.9% hit@1` auf LoCoMo, `58%` weniger Tokens bei wiederholten Repo-Aufgaben und `0.7–0.8 ms` In-Process-Lookups (`deja bench recall`)."
  - `repository/docs/readme/README.de.md`: "**Token-Kosten (`Bench` A/B):** 53,558 vs 126,222 Tokens ohne Speicher; 52,815 vs 103,443 in alternierenden 11-Run-Reihen (**`58%` weniger Tokens**)."
  - `repository/docs/readme/README.de.md`: "**Gemessene Store-Latenz (2,419–2,754 Sessions, 179k–358k Nachrichten, 1.9–5.7 GB):** 0.7–0.8 ms Median In-Process-Lookup (~15 ms auf LongMemEval-S-Heuhaufen), `~0.2–0.25 s` CLI End-to-End inkl."
- **Delivered by:**
  - `docs/guide/benchmarks.html::DocsGuideBenchmarksPage`, matched on named by the model while reading the business documents

## Search existing coding-agent history

Indexes saved transcripts from compatible coding agents and makes them searchable without a background capture daemon or API keys.

- **Sources:**
  - `repository/docs/readme/README.es.md`: "Los agentes de programación ya guardan sus transcripciones localmente en almacenes JSONL y SQLite (`~/.claude`, `~/.codex`, Cursor `state.vscdb`, OpenCode, Gemini CLI, Hermes y el resto de los clientes compatibles)."
  - `repository/docs/readme/README.es.md`: "`deja` indexa esas transcripciones directamente en un índice invertido append-only bajo `~/.cache/deja` y expone la memoria mediante TUI en terminal, CLI, servidor MCP y hooks de ciclo de vida."
  - `repository/docs/readme/README.es.md`: "**Funciona desde el primer día sobre el historial existente.** Busca en transcripciones ya guardadas de los [54 agentes](#supported-harnesses) sin daemon de captura en segundo plano ni claves API."
- **Delivered by:**
  - `internal/sources/sqlite_cursor.go::captureSQLiteTableCursor`, matched on name "capture" in captureSQLiteTableCursor; name "lite" in captureSQLiteTableCursor; name "cursor" in captureSQLiteTableCursor; +21 more
  - `internal/sources/hermes.go::CaptureHermesDBCursor`, matched on name "capture" in CaptureHermesDBCursor; name "cursor" in CaptureHermesDBCursor; name "herm" in CaptureHermesDBCursor; +21 more

## Recover and attribute code changes

Uses recorded edits, read files, and commands to recover overwritten uncommitted changes and connect commits or lines to their originating sessions.

- **Sources:**
  - `repository/docs/readme/README.es.md`: "**Recuperación de código y atribución (`deja restore`, `deja blame`, `deja origin`).** Indexa fragmentos editados registrados, archivos leídos y comandos con código de salida para restaurar cambios sin commit sobrescritos y mapear commits o líneas a sus sesiones de origen."
- **Delivered by:**
  - `cmd/deja/origin.go::attributeOriginCommit`, matched on name "attribute" in attributeOriginCommit; name "origin" in attributeOriginCommit; name "commit" in attributeOriginCommit

## Track decision status and stale references

Marks rejected approaches so they are surfaced in future results and warns when referenced files have changed since a session.

- **Sources:**
  - `repository/docs/readme/README.es.md`: "**Ciclo de vida de decisiones y detección de obsolescencia.** `deja promote <id> --state rejected` marca enfoques descartados en futuros resultados (`--state accepted` revierte la marca); la búsqueda avisa si los archivos referenciados cambiaron desde la sesión."
- **Delivered by:** _no linked components_

## Share curated memory through Git

Exports filtered, redacted notes to repository memory that can be merged across branches.

- **Sources:**
  - `repository/docs/readme/README.es.md`: "**Memoria compartida en el repositorio.** `deja repo add` exporta notas filtradas y redactadas a `.deja/memory.jsonl` con `merge=union` para fusiones Git sin conflictos ([detalles](#memory-in-the-repository))."
  - `repository/docs/readme/README.es.md`: "Para compartir decisiones comprobadas y callejones sin salida con el equipo vía Git, promueve candidatos desde tu historial local hacia `.deja/memory.jsonl`:"
  - `repository/docs/readme/README.es.md`: "Las entradas se redactan al escribir (las que contienen secretos se rechazan), se ordenan por hash de contenido y usan `merge=union` en `.deja/.gitattributes` para evitar conflictos entre ramas paralelas."
- **Delivered by:** _no linked components_

## Keep indexing and search local

Indexing and search run locally without remote inference.

- **Sources:**
  - `repository/docs/readme/README.es.md`: "La indexación y la búsqueda corren íntegramente en local, sin inferencia remota."
- **Delivered by:** _no linked components_

## Broad cross-agent coverage

Supports transcript stores across 54 clients and provides a single Go binary.

- **Sources:**
  - `repository/docs/readme/README.es.md`: "**deja-vu** (índice de transcripciones) | Almacenes completos en 54 clientes | Ninguno | Binario Go único | `deja restore <path>`"
- **Delivered by:** _no linked components_

## Native integration options

`deja install --auto` configures integrations, and dedicated ecosystem packages are available that coexist without duplicate registrations.

- **Sources:**
  - `repository/docs/readme/README.es.md`: "`deja install --auto` deja todas las integraciones configuradas."
  - `repository/docs/readme/README.es.md`: "Quienes prefieran los gestores nativos de cada ecosistema cuentan con paquetes dedicados que coexisten sin registros duplicados:"
- **Delivered by:** _no linked components_

## Optional hybrid vector reranking

Point `DEJA_EMBED_URL` to a local Ollama or LM Studio instance, or another OpenAI-compatible endpoint, to enable hybrid vector reranking over BM25.

- **Sources:**
  - `repository/docs/readme/README.es.md`: "Apunta `DEJA_EMBED_URL` en `deja embed` hacia Ollama local, LM Studio o cualquier endpoint compatible con OpenAI para activar reordenación vectorial híbrida sobre BM25."
  - `repository/docs/readme/README.hi.md`: "BM25 के ऊपर हाइब्रिड वेक्टर री-रैंकिंग सक्षम करने के लिए `deja embed` में `DEJA_EMBED_URL` को लोकल Ollama, LM Studio या OpenAI-संगत एम्बेडिंग एंडपॉइंट पर सेट करें। एंडपॉइंट कॉन्फ़िगर न होने या अनुपलब्ध होने पर भी शब्द-आधारित खोज और MCP रिकॉल सामान्य चलते हैं।"
  - `repository/docs/readme/README.ja.md`: "`DEJA_EMBED_URL` で `deja embed` をローカルの Ollama、LM Studio、または OpenAI 互換埋め込みエンドポイントへ向けると、BM25 上にハイブリッドベクトル再順位付けを追加できます。エンドポイント未設定・到達不能時も語彙検索と MCP 想起は通常通り動作します。"
  - `repository/docs/readme/README.ko.md`: "`DEJA_EMBED_URL`로 `deja embed`를 로컬 Ollama, LM Studio 또는 OpenAI 호환 임베딩 엔드포인트에 연결하면 BM25 위에 하이브리드 벡터 재정렬을 활성화할 수 있습니다."
  - `repository/docs/readme/README.ko.md`: "엔드포인트가 미설정이거나 연결되지 않아도 어휘 검색과 MCP 회상은 정상 작동합니다."
- **Delivered by:**
  - `docs/guide/search.html::DocsGuideSearchPage`, matched on named by the model while reading the business documents

## Reported retrieval and token results

The README reports 88.9% hit@1 on 470 cleaned LongMemEval-S questions, 88.2% hit@1 and 97.2% R@5 on 500 complete questions, 71.9% hit@1 on LoCoMo, and 58% fewer tokens in repeated repository tasks.

- **Sources:**
  - `repository/docs/readme/README.es.md`: "88.9% hit@1 (470 preguntas limpiadas en LongMemEval-S), `88.2% hit@1` y `97.2% R@5` (500 preguntas completas), `71.9% hit@1` en LoCoMo, `58%` menos tokens en tareas repetidas del repositorio y consultas en proceso de `0.7–0.8 ms` (`deja bench recall`)."
- **Delivered by:**
  - `docs/guide/benchmarks.html::DocsGuideBenchmarksPage`, matched on named by the model while reading the business documents

## Search existing coding-agent histories retroactively

Search transcripts already created by 54 supported agents, without a background capture daemon or API key.

- **Sources:**
  - `repository/docs/readme/README.fr.md`: "**Rétroactif dès le premier jour.** Les transcriptions existantes des [54 agents](#supported-harnesses) sont immédiatement interrogeables — sans démon de capture en arrière-plan ni clé API."
- **Delivered by:**
  - `cmd/deja/mcp_instructions.go::mcpInstructions`, matched on named by the model while reading the business documents

## Encrypted session sync across machines

Exchange encrypted session deltas, pinned memories, and deletion markers between workstations and remote servers.

- **Sources:**
  - `repository/docs/readme/README.fr.md`: "**Synchronisation SSH chiffrée entre machines (`deja sync ssh`).** Échange les deltas de sessions chiffrés, mémoires épinglées et marqueurs de suppression entre postes et serveurs distants."
- **Delivered by:** _no linked components_

## Restore overwritten code and trace its origin

Use recorded edits, opened files, and commands to recover overwritten uncommitted changes and connect commits or lines to their originating sessions.

- **Sources:**
  - `repository/docs/readme/README.fr.md`: "**Restauration de code et attribution (`deja restore`, `deja blame`, `deja origin`).** Indexe les éditions enregistrées, fichiers ouverts et commandes avec code de retour pour restaurer des modifications non committées écrasées et relier commits ou lignes aux sessions d'origine."
- **Delivered by:** _no linked components_

## Curate decisions and flag stale references

Mark rejected leads so they are flagged in later results, and receive warnings when cited files have changed since the session.

- **Sources:**
  - `repository/docs/readme/README.fr.md`: "**Cycle de vie des décisions et alerte de péremption.** `deja promote <id> --state rejected` signale les pistes écartées dans les prochains résultats (`--state accepted` annule le marquage) ; la recherche avertit si des fichiers cités ont changé depuis la session."
- **Delivered by:** _no linked components_

## Share curated memory through a repository

Export filtered, redacted notes to a repository memory file designed for conflict-free Git merging.

- **Sources:**
  - `repository/docs/readme/README.fr.md`: "**Mémoire partagée du dépôt.** `deja repo add` exporte des notes filtrées et caviardées vers `.deja/memory.jsonl` avec `merge=union` pour une fusion Git sans conflit ([détails](#memory-in-the-repository))."
- **Delivered by:** _no linked components_

## Broad AI-agent compatibility

The transcript index is listed for 54 clients, with direct integrations and ecosystem-specific packages documented for multiple agents and tools.

- **Sources:**
  - `repository/docs/readme/README.fr.md`: "**deja-vu** (index des transcriptions) | Dépôts complets sur 54 clients | Aucune | Binaire Go unique | `deja restore <path>`"
  - `repository/docs/readme/README.fr.md`: "`deja install --auto` câble toutes les intégrations directement."
  - `repository/docs/readme/README.fr.md`: "opencode | npm `opencode-deja` | `opencode plugin add opencode-deja`"
  - `repository/docs/readme/README.fr.md`: "Les skills autonomes (`npx skills add https://github.com/vshulcz/deja-vu --skill deja-search`, `openclaw skills install @vshulcz/deja-search`, `hermes skills install vshulcz/deja-vu/skills/deja-search`) appellent le binaire `deja` installé."
- **Not in the sources:** The quotes show one ecosystem package and multiple skills, but do not establish ecosystem-specific packages for multiple agents and tools.
- **Delivered by:** _no linked components_

## Optional hybrid vector search

Configure an embedding endpoint to add vector reranking on top of BM25; without an available endpoint, lexical search and MCP recall continue to work.

- **Sources:**
  - `repository/docs/readme/README.fr.md`: "Pointez `DEJA_EMBED_URL` sur `deja embed` vers Ollama local, LM Studio ou un point de terminaison compatible OpenAI pour activer le reclassement vectoriel hybride par-dessus BM25."
  - `repository/docs/readme/README.fr.md`: "Sans endpoint configuré ni accessible, la recherche lexicale et le rappel MCP continuent normalement."
  - `repository/docs/readme/README.pt.md`: "Aponte `DEJA_EMBED_URL` no `deja embed` para Ollama local, LM Studio ou um endpoint compatível com OpenAI para habilitar reranqueamento vetorial híbrido sobre BM25."
  - `repository/docs/readme/README.pt.md`: "Sem endpoint configurado ou acessível, a busca lexical e o recall MCP continuam funcionando normalmente."
- **Delivered by:**
  - `docs/guide/search.html::DocsGuideSearchPage`, matched on named by the model while reading the business documents

## Reported retrieval and token-efficiency results

The documented benchmarks report 88.9% hit@1 on 470 LongMemEval-S questions, 97.2% R@5 across 500 questions, 71.9% hit@1 on LoCoMo, and 58% fewer tokens on repeated repository tasks.

- **Sources:**
  - `repository/docs/readme/README.fr.md`: "88.9% hit@1 (470 questions nettoyées sur LongMemEval-S), `88.2% hit@1` et `97.2% R@5` (500 questions au total), `71.9% hit@1` sur LoCoMo, `58%` de tokens en moins sur les tâches répétées de dépôt et recherche en processus à `0.7–0.8 ms` (`deja bench recall`)."
- **Delivered by:**
  - `docs/guide/benchmarks.html::DocsGuideBenchmarksPage`, matched on named by the model while reading the business documents

## Cross-agent transcript indexing

deja-vu is described as a transcript index covering the full stores of 54 agents, with a single Go binary and a restore command.

- **Sources:**
  - `repository/docs/readme/README.hi.md`: "**deja-vu** (ट्रांसक्रिप्ट इंडेक्स) | 54 एजेंट्स के पूर्ण स्टोर | कोई नहीं | एक Go बाइनरी | `deja restore <path>`"
- **Delivered by:** _no linked components_

## Local memory from existing coding-agent sessions

Provides coding agents with local memory by reading session logs already on disk, rather than requiring future sessions to be recorded first.

- **Sources:**
  - `repository/docs/readme/README.hi.md`: "<p align="center"><b>54 कोडिंग एजेंट के लिए तुरंत उपलब्ध लोकल मेमोरी — आपके डिस्क पर पहले से मौजूद सेशन लॉग पढ़ता है।</b><br> एजेंट-से-एजेंट हैंडऑफ &middot; मशीनों के बीच एन्क्रिप्टेड SSH सिंक &middot; <b>0</b> LLM कॉल, <b>$0</b> API लागत &middot; SQLite FTS5 &middot; एक Go बाइनरी।</p>"
- **Delivered by:**
  - `cmd/deja/mcp_instructions.go::mcpInstructions`, matched on named by the model while reading the business documents

## No LLM calls or API cost

The README claims zero LLM calls and $0 in API costs.

- **Sources:**
  - `repository/docs/readme/README.hi.md`: "<p align="center"><b>54 कोडिंग एजेंट के लिए तुरंत उपलब्ध लोकल मेमोरी — आपके डिस्क पर पहले से मौजूद सेशन लॉग पढ़ता है।</b><br> एजेंट-से-एजेंट हैंडऑफ &middot; मशीनों के बीच एन्क्रिप्टेड SSH सिंक &middot; <b>0</b> LLM कॉल, <b>$0</b> API लागत &middot; SQLite FTS5 &middot; एक Go बाइनरी।</p>"
  - `repository/docs/readme/README.hi.md`: "**deja-vu** | **हाँ** — 55 एजेंट (`36/100` hit@5) | **नहीं** (`$0`) | **477 टोकन** (1 टूल) | **13.6 s** (`97 ms` p50) | **18.6 MB** Go बाइनरी, कोई डेमन नहीं"
- **Delivered by:** _no linked components_

## Local, lightweight operation

Described as a Go binary using SQLite FTS5, with no daemon; the README gives an 18.6 MB binary size.

- **Sources:**
  - `repository/docs/readme/README.hi.md`: "<p align="center"><b>54 कोडिंग एजेंट के लिए तुरंत उपलब्ध लोकल मेमोरी — आपके डिस्क पर पहले से मौजूद सेशन लॉग पढ़ता है।</b><br> एजेंट-से-एजेंट हैंडऑफ &middot; मशीनों के बीच एन्क्रिप्टेड SSH सिंक &middot; <b>0</b> LLM कॉल, <b>$0</b> API लागत &middot; SQLite FTS5 &middot; एक Go बाइनरी।</p>"
  - `repository/docs/readme/README.hi.md`: "**deja-vu** | **हाँ** — 55 एजेंट (`36/100` hit@5) | **नहीं** (`$0`) | **477 टोकन** (1 टूल) | **13.6 s** (`97 ms` p50) | **18.6 MB** Go बाइनरी, कोई डेमन नहीं"
- **Delivered by:** _no linked components_

## Encrypted sync between machines

Supports encrypted SSH sync between machines.

- **Sources:**
  - `repository/docs/readme/README.hi.md`: "<p align="center"><b>54 कोडिंग एजेंट के लिए तुरंत उपलब्ध लोकल मेमोरी — आपके डिस्क पर पहले से मौजूद सेशन लॉग पढ़ता है।</b><br> एजेंट-से-एजेंट हैंडऑफ &middot; मशीनों के बीच एन्क्रिप्टेड SSH सिंक &middot; <b>0</b> LLM कॉल, <b>$0</b> API लागत &middot; SQLite FTS5 &middot; एक Go बाइनरी।</p>"
  - `repository/README.md`: "**Cross-machine SSH sync (`deja sync ssh`).** Syncs encrypted session deltas, pinned memories, and tombstones between workstations and remote devboxes over SSH."
- **Delivered by:** _no linked components_

## Agent-to-agent handoff

Supports handing session context from one coding agent to another.

- **Sources:**
  - `repository/docs/readme/README.hi.md`: "<p align="center"><b>54 कोडिंग एजेंट के लिए तुरंत उपलब्ध लोकल मेमोरी — आपके डिस्क पर पहले से मौजूद सेशन लॉग पढ़ता है।</b><br> एजेंट-से-एजेंट हैंडऑफ &middot; मशीनों के बीच एन्क्रिप्टेड SSH सिंक &middot; <b>0</b> LLM कॉल, <b>$0</b> API लागत &middot; SQLite FTS5 &middot; एक Go बाइनरी।</p>"
  - `repository/docs/readme/README.hi.md`: "`handoff` | सेशन ID या क्लाइंट नाम | `harness?` | दूसरे एजेंट पर जारी रखने के लिए संरचित पैकेट।"
- **Delivered by:** _no linked components_

## Cross-agent history indexing

Describes deja-vu as directly indexing the full histories of 55 coding agents.

- **Sources:**
  - `repository/docs/readme/README.ja.md`: "**deja-vu**（ログ直接索引） | 55 のコーディングエージェント全履歴 | 不要 | 単一 Go バイナリ | `deja restore <path>`"
- **Delivered by:** _no linked components_

## Published benchmark results

Reports 88.9% hit@1 on a 470-question LongMemEval-S clean set, 71.9% hit@1 on LoCoMo, 58% fewer tokens on repeated tasks, and 0.7–0.8 ms in-process search.

- **Sources:**
  - `repository/docs/readme/README.ja.md`: "470 問の LongMemEval-S クリーンセットで 88.9% hit@1（全 500 問で `88.2% hit@1`、`97.2% R@5`）、LoCoMo で `71.9% hit@1`、反復タスクでトークン `58%` 削減、プロセス内検索 `0.7–0.8 ms`（`deja bench recall`）。再現ドライバはリポジトリに含まれます（[ベンチマークガイド](https://vshulcz.github.io/deja-vu/guide/benchmarks.html)）。"
- **Delivered by:**
  - `docs/guide/benchmarks.html::DocsGuideBenchmarksPage`, matched on name "benchmark" in DocsGuideBenchmarksPage; name "guide" in DocsGuideBenchmarksPage; path "html" in docs/guide/benchmarks.html; +15 more

## Native packages coexist with automatic installation

Says native ecosystem packages coexist with `deja install --auto` without duplicate registration.

- **Sources:**
  - `repository/docs/readme/README.ja.md`: "`deja install --auto` ですべて直接配線されますが、エコシステムごとのネイティブパッケージも公開されており、二重登録を起こさず共存します："
- **Delivered by:** _no linked components_

## Persistent, cross-agent session memory

Indexes existing on-disk histories from 55 coding agents and makes them retrievable through the terminal UI, CLI, MCP server, and lifecycle hooks.

- **Sources:**
  - `repository/docs/readme/README.ja.md`: "<p align="center"><b>55 のコーディングエージェントのためのローカル永続メモリ — ディスク上の既存セッション履歴をそのまま参照。</b><br> エージェント間引き継ぎ &middot; 暗号化 SSH マシン間同期 &middot; LLM 呼び出し <b>0</b> 回、API コスト <b>$0</b> &middot; SQLite FTS5 &middot; 単一 Go バイナリ。</p>"
  - `repository/docs/readme/README.ja.md`: "コーディングエージェントはすでにローカルの JSONL や SQLite（`~/.claude`、`~/.codex`、Cursor `state.vscdb`、OpenCode、Gemini CLI、Hermes ほか対応エージェント）へ会話ログを書き出しています。`deja` はそれらをそのまま索引化して `~/.cache/deja` 配下の追記型転置インデックスへ格納し、ターミナル TUI、CLI、MCP サーバー、ライフサイクルフックから瞬時に引き出せるようにします。"
  - `repository/docs/readme/README.ja.md`: "全 55 のコーディングエージェントが同一のインデックス・CLI・MCP サーバーを共有します（`DEJA_*_ROOT` や各ツール独自の環境変数を尊重、[セッション形式レジストリ](https://vshulcz.github.io/deja-vu/registry/README.html)）。TRAE IDE のログは暗号化 DB にあるため、`deja install trae-ide` は会話ログを読み込まず MCP とスキル（IDE 設定後に `trae-ide-auto` でフック）を配線します。"
- **Not in the sources:** The quotes say TRAE IDE logs are not read, so they do not support indexing existing histories from all 55 agents.
- **Delivered by:** _no linked components_

## Local operation without inference API costs

Indexing and search run locally without external inference API calls; the README also claims zero LLM calls and $0 API cost.

- **Sources:**
  - `repository/docs/readme/README.ja.md`: "<p align="center"><b>55 のコーディングエージェントのためのローカル永続メモリ — ディスク上の既存セッション履歴をそのまま参照。</b><br> エージェント間引き継ぎ &middot; 暗号化 SSH マシン間同期 &middot; LLM 呼び出し <b>0</b> 回、API コスト <b>$0</b> &middot; SQLite FTS5 &middot; 単一 Go バイナリ。</p>"
  - `repository/docs/readme/README.ja.md`: "インデックス構築と検索はすべてローカルで完結し、外部推論 API は呼び出しません。ネットワーク通信が発生するのは明示的な `deja update`／`deja sync ssh`、`deja doctor` のバージョン確認、設定された `deja embed` エンドポイント、および日次リリース確認（`DEJA_OFFLINE=1` または `DEJA_NO_UPDATE_NOTICE=1` で無効化可）のみです。"
- **Delivered by:** _no linked components_

## Cross-agent continuity

Provides handoff between agents and can resume a session in its original agent.

- **Sources:**
  - `repository/docs/readme/README.ja.md`: "<p align="center"><b>55 のコーディングエージェントのためのローカル永続メモリ — ディスク上の既存セッション履歴をそのまま参照。</b><br> エージェント間引き継ぎ &middot; 暗号化 SSH マシン間同期 &middot; LLM 呼び出し <b>0</b> 回、API コスト <b>$0</b> &middot; SQLite FTS5 &middot; 単一 Go バイナリ。</p>"
  - `repository/docs/readme/README.ja.md`: "`deja resume <id>` | 元のエージェントでセッションを再開（`--app` で Codex デスクトップを起動）。"
  - `repository/docs/readme/README.ja.md`: "`handoff` | セッション id またはターゲット名 | `harness?` | 別エージェントで続行するための構造化引き継ぎパケット。"
- **Delivered by:** _no linked components_

## Encrypted machine-to-machine sync

Supports encrypted SSH synchronization of session history between machines.

- **Sources:**
  - `repository/docs/readme/README.ja.md`: "<p align="center"><b>55 のコーディングエージェントのためのローカル永続メモリ — ディスク上の既存セッション履歴をそのまま参照。</b><br> エージェント間引き継ぎ &middot; 暗号化 SSH マシン間同期 &middot; LLM 呼び出し <b>0</b> 回、API コスト <b>$0</b> &middot; SQLite FTS5 &middot; 単一 Go バイナリ。</p>"
  - `repository/docs/readme/README.ja.md`: "`deja sync export\|import\|ssh` | ウォーターマーク付き・冪等・追記型のマシン間履歴同期。"
- **Delivered by:** _no linked components_

## Recover useful context from past work

Offers commands to restore work in progress, find successful commands after an error, and trace sessions associated with files or commits.

- **Sources:**
  - `repository/docs/readme/README.ja.md`: "`deja wip` | このディレクトリの最新セッションから作業中タスク・決定事項・編集ファイル・直近コマンドを復元。"
  - `repository/docs/readme/README.ja.md`: "`deja blame <path>[:line]` | ファイルを議論・編集したセッション一覧、または git コミットと編集履歴による行単位の帰属追跡（`--attribution`・`--json`・`--git-note`）。"
  - `repository/docs/readme/README.ja.md`: "`deja origin [rev\|range]` | コミットまたは範囲を元のエージェントセッションとユーザープロンプトへ対応付け（`attributed`・`uncertain`・`unknown`）。"
  - `repository/docs/readme/README.ja.md`: "`deja fix <error>` | 同一のエラー出力後に成功した修復コマンド履歴を表示（破壊的操作は除外）。"
- **Delivered by:**
  - `cmd/deja/origin.go::gitOriginCommits`, matched on name "origin" in gitOriginCommits; name "commit" in gitOriginCommits; name "git" in gitOriginCommits; +1 more
  - `cmd/deja/origin.go::gitOriginOneCommit`, matched on name "origin" in gitOriginOneCommit; name "commit" in gitOriginOneCommit; name "git" in gitOriginOneCommit

## Search existing coding-agent history locally

Indexes existing session logs from supported coding agents for immediate historical search without a capture daemon, API key, LLM calls, or API costs.

- **Sources:**
  - `repository/docs/readme/README.ko.md`: "<p align="center"><b>53개 코딩 에이전트를 위한 즉각적인 로컬 메모리 — 디스크에 이미 남아 있는 세션 로그를 바로 읽습니다.</b><br> 에이전트 간 작업 인계 &middot; 암호화된 머신 간 SSH 동기화 &middot; LLM 호출 <b>0</b>회, API 비용 <b>$0</b> &middot; SQLite FTS5 &middot; 단일 Go 바이너리.</p>"
  - `repository/docs/readme/README.ko.md`: "**첫날부터 과거 기록까지 소급 검색.** 백그라운드 캡처 데몬이나 API 키 없이도 전체 [53개 에이전트](#supported-harnesses)의 기존 세션을 즉시 검색할 수 있습니다."
- **Delivered by:** _no linked components_

## Restore context after compaction

Extracts ongoing work, decisions, edited files, and verification commands at compaction, then provides a size-limited recovery packet for the next turn.

- **Sources:**
  - `repository/docs/readme/README.ko.md`: "**`/compact` 및 컨텍스트 초기화 이후에도 맥락 유지.** 압축 시작 시 진행 작업, 확정 결정, 수정 파일, 검증 명령을 추출해 다음 턴에 크기 제한이 있는 복구 패킷으로 다시 주입합니다([세부 정보](../compaction.md))."
- **Delivered by:**
  - `cmd/deja/hook_prompt.go::promptDigestBodyWithLeadAndOverflowShown`, matched on named by the model while reading the business documents
  - `cmd/deja/hook_context.go::sessionStartRuleMarker`, matched on named by the model while reading the business documents

## Synchronize session history across machines

Uses SSH to synchronize encrypted session deltas, pinned memories, and deletion markers between local workstations and remote development servers.

- **Sources:**
  - `repository/docs/readme/README.ko.md`: "**머신 간 암호화 SSH 동기화(`deja sync ssh`).** SSH 명령 하나로 로컬 워크스테이션과 원격 개발 서버 사이에 암호화된 세션 델타, 고정 메모리, 삭제 마커를 동기화합니다."
- **Delivered by:** _no linked components_

## Recover changes and trace their origins

Indexes edit spans, opened files, and shell commands with exit codes to help recover overwritten uncommitted changes and connect commits or lines to originating sessions.

- **Sources:**
  - `repository/docs/readme/README.ko.md`: "**코드 복구 및 추적(`deja restore`, `deja blame`, `deja origin`).** 편집 스팬, 열었던 파일, 종료 코드가 기록된 셸 명령을 인덱싱해 커밋 전 덮어쓴 변경을 복구하고 커밋이나 특정 줄을 원본 세션과 연결합니다."
- **Delivered by:**
  - `docs/guide/recover-overwritten-files.html::DocsGuideRecoverOverwrittenFilesPage`, matched on name "overwritt" in DocsGuideRecoverOverwrittenFilesPage; name "recov" in DocsGuideRecoverOverwrittenFilesPage; description "uncommitt" in its description; +10 more

## Track decision status and stale context

Can mark a rejected approach so later search results warn about it, and can flag when workspace files have changed since a session.

- **Sources:**
  - `repository/docs/readme/README.ko.md`: "**결정 수명주기 및 노후 경고.** `deja promote <id> --state rejected`는 철회된 접근법을 이후 검색 결과에 경고로 표시하며(`--state accepted`로 되돌림), 세션 이후 워크스페이스 파일이 바뀌면 검색 시 알려줍니다."
- **Delivered by:** _no linked components_

## Share project memory with a team

Exports masked project notes to `.deja/memory.jsonl` and uses Git union merging to combine additions from parallel branches without conflicts.

- **Sources:**
  - `repository/docs/readme/README.ko.md`: "**팀 저장소 공유 메모리.** `deja repo add`로 마스킹된 핵심 노트를 `.deja/memory.jsonl`로 내보내고 git `merge=union` 병합으로 충돌 없이 공유합니다([세부 정보](#memory-in-the-repository))."
  - `repository/docs/readme/README.ko.md`: "로컬 에이전트 기록에서 검증된 프로젝트 결정과 시행착오를 골라 `.deja/memory.jsonl`로 팀과 공유할 수 있습니다:"
  - `repository/docs/readme/README.ko.md`: "기록 시 자동으로 시크릿을 마스킹하며(자격 증명 패턴이 남아 있으면 거부), 콘텐츠 해시 순으로 정렬된 JSON Lines로 저장되고 `.deja/.gitattributes`의 `merge=union`과 결합해 병렬 브랜치 추가가 충돌 없이 병합됩니다."
- **Delivered by:** _no linked components_

## Keep indexing lightweight and incremental

Describes incremental freshness checks of about 50 ms and an index around 4% of multi-gigabyte repositories, with known secrets masked during indexing.

- **Sources:**
  - `repository/docs/readme/README.ko.md`: "**증분 인덱싱과 자격 증명 마스킹.** 추가 전용 `records.bin`, 토큰 버킷 오버레이, 워터마크 `manifest.gob` 덕분에 반복 신선도 검사는 ~50 ms, 다중 GB 저장소 대비 인덱스 크기는 ~4% 수준을 유지하며 알려진 시크릿은 인덱싱 시 마스킹됩니다([아키텍처](../ARCHITECTURE.md), [개인정보 보호](#privacy))."
- **Delivered by:** _no linked components_

## One index and interface for many agents

The supported coding agents share one index, CLI, and MCP server.

- **Sources:**
  - `repository/docs/readme/README.ko.md`: "지원하는 53개 코딩 에이전트가 모두 하나의 인덱스, CLI, MCP 서버를 공유합니다(`DEJA_*_ROOT` 및 업스트림 경로 환경 변수 지원, [세션 형식 레지스트리](https://vshulcz.github.io/deja-vu/registry/README.html))."
- **Delivered by:**
  - `docs/registry/README.html::DocsRegistryREADMEPage`, matched on name "readme" in DocsRegistryREADMEPage; name "registry" in DocsRegistryREADMEPage; path "html" in docs/registry/README.html; +7 more

## Local-first operation

Indexing and search run entirely locally without remote inference.

- **Sources:**
  - `repository/docs/readme/README.ko.md`: "인덱싱과 검색은 원격 추론 없이 전적으로 로컬에서 실행됩니다."
- **Delivered by:** _no linked components_

## Broad cross-harness session history

The session-log index covers full records across 53 harnesses.

- **Sources:**
  - `repository/docs/readme/README.ko.md`: "**deja-vu** (세션 로그 인덱스) | 53개 하네스 전체 기록 | 없음 | 단일 Go 바이너리 | `deja restore <path>`"
- **Delivered by:** _no linked components_

## Measured recall, token use, and lookup performance

The README reports 88.9% hit@1 on a 470-question LongMemEval-S set, 71.9% hit@1 on LoCoMo, 58% fewer tokens on repeated repository tasks, and 0.7–0.8 ms in-process lookup.

- **Sources:**
  - `repository/docs/readme/README.ko.md`: "470문항 LongMemEval-S 정제 세트에서 88.9% hit@1(전체 500문항 기준 `88.2% hit@1`, `97.2% R@5`), LoCoMo `71.9% hit@1`, 반복 저장소 작업 토큰 `58%` 절감, 인프로세스 조회 `0.7–0.8 ms`(`deja bench recall`)."
- **Delivered by:**
  - `docs/guide/benchmarks.html::DocsGuideBenchmarksPage`, matched on named by the model while reading the business documents

## Busca retroativa em históricos de agentes

Indexa transcrições anteriores de 54 agentes para que fiquem pesquisáveis imediatamente, sem daemon de captura em segundo plano nem chaves de API.

- **Sources:**
  - `repository/docs/readme/README.pt.md`: "**Retroativo desde o primeiro dia.** Transcrições anteriores de todos os [54 agentes](#supported-harnesses) ficam pesquisáveis imediatamente, sem daemon de captura em segundo plano nem chaves de API."
  - `repository/docs/readme/README.pt.md`: "Todos os 54 agentes de programação suportados compartilham o mesmo índice, CLI e servidor MCP (`DEJA_*_ROOT` e variáveis nativas são respeitadas; [registro de formatos de sessão](https://vshulcz.github.io/deja-vu/registry/README.html))."
- **Delivered by:**
  - `docs/registry/README.html::DocsRegistryREADMEPage`, matched on name "readme" in DocsRegistryREADMEPage; name "registry" in DocsRegistryREADMEPage; path "html" in docs/registry/README.html; +6 more

## Retomada após compactação de contexto

Extrai trabalho ativo, decisões, arquivos alterados e comandos de verificação antes da compactação e injeta um pacote limitado de recuperação no turno seguinte.

- **Sources:**
  - `repository/docs/readme/README.pt.md`: "**Sobrevive ao `/compact` e a reinícios de contexto.** Extrai trabalho ativo, decisões tomadas, arquivos alterados e comandos de verificação antes da compactação e injeta um pacote limitado de recuperação no próximo turno ([detalhes](../compaction.md))."
- **Delivered by:**
  - `cmd/deja/hook_prompt.go::promptDigestBodyWithLeadAndOverflowShown`, matched on named by the model while reading the business documents

## Transição entre agentes

Transfere objetivo, regras duráveis, arquivos modificados, validações aprovadas e trabalho em aberto de um agente para outro.

- **Sources:**
  - `repository/docs/readme/README.pt.md`: "**Transição entre agentes (`deja handoff`).** Transfere objetivo, regras duráveis, arquivos modificados, validações aprovadas e trabalho em aberto de um agente para outro."
- **Delivered by:**
  - `cmd/deja/install_continue.go::continuePromptBody`, matched on named by the model while reading the business documents

## Sincronização criptografada entre máquinas

Permite trocar deltas de sessões criptografados, memórias fixadas e tombstones entre máquinas locais e devboxes remotos via SSH.

- **Sources:**
  - `repository/docs/readme/README.pt.md`: "**Sincronização SSH criptografada entre máquinas (`deja sync ssh`).** Troca deltas de sessões criptografados, memórias fixadas e tombstones entre máquinas locais e devboxes remotos."
- **Delivered by:** _no linked components_

## Recuperação e atribuição de código

Registra edições, arquivos abertos e comandos com código de saída para ajudar a restaurar edições sobrescritas e associar commits ou linhas às sessões de origem.

- **Sources:**
  - `repository/docs/readme/README.pt.md`: "**Recuperação de código e atribuição (`deja restore`, `deja blame`, `deja origin`).** Indexa blocos de edição registrados, arquivos abertos e comandos com código de saída para restaurar edições não commitadas sobrescritas e associar commits ou linhas às sessões de origem."
- **Not in the sources:** The quotes limit restoration to overwritten uncommitted edits.
- **Delivered by:** _no linked components_

## Ciclo de vida de decisões e aviso de defasagem

Permite marcar abordagens como rejeitadas para sinalizá-las em buscas futuras e avisa quando arquivos referenciados mudaram desde a sessão.

- **Sources:**
  - `repository/docs/readme/README.pt.md`: "**Ciclo de vida de decisões e aviso de defasagem.** `deja promote <id> --state rejected` sinaliza abordagens descartadas em buscas futuras (`--state accepted` remove a marca); a busca alerta quando arquivos referenciados mudaram após a sessão."
- **Delivered by:** _no linked components_

## Memória compartilhada no repositório

Permite exportar notas curadas e redigidas para um arquivo do repositório, com configuração de merge para combinar alterações de branches paralelas.

- **Sources:**
  - `repository/docs/readme/README.pt.md`: "**Memória compartilhada no repositório.** `deja repo add` exporta notas curadas e redigidas para `.deja/memory.jsonl` com `merge=union` para merge Git sem conflitos ([detalhes](#memory-in-the-repository))."
  - `repository/docs/readme/README.pt.md`: "Para compartilhar decisões validadas e becos sem saída com a equipe via Git, promova candidatos do seu histórico local para `.deja/memory.jsonl`:"
  - `repository/docs/readme/README.pt.md`: "As entradas são redigidas na gravação (segredos são bloqueados), ordenadas por hash de conteúdo e configuradas com `merge=union` em `.deja/.gitattributes` para mesclar alterações de branches paralelas sem conflitos."
- **Delivered by:** _no linked components_

## Indexação incremental e proteção de segredos

Usa indexação incremental e mascara padrões conhecidos de credenciais durante a indexação; o documento informa verificações repetidas em cerca de 50 ms e índice em torno de 4% do armazenamento de origem.

- **Sources:**
  - `repository/docs/readme/README.pt.md`: "**Indexação incremental e redação.** `records.bin` append-only, camadas de buckets de tokens e `manifest.gob` com marca d'água mantêm verificações repetidas em ~50 ms e o índice em ~4% de armazenamentos multi-GB; segredos conhecidos são mascarados ao indexar ([arquitetura](../ARCHITECTURE.md), [privacidade](#privacy))."
- **Delivered by:** _no linked components_

## Busca e indexação locais

A indexação e a busca são executadas localmente, sem inferência remota; o binário também pode ser usado sem integrar clientes.

- **Sources:**
  - `repository/docs/readme/README.pt.md`: "O binário isolado executa indexação, busca, `show`, `ctx` e `blame` integralmente sem integração com clientes; rodar `deja install` para configurar MCP e hooks é opcional (`optional`)."
  - `repository/docs/readme/README.pt.md`: "Indexação e busca rodam totalmente locais, sem inferência remota."
- **Delivered by:** _no linked components_

## Várias formas de acessar a memória

Expõe a memória por TUI, CLI, servidor MCP e hooks de ciclo de vida.

- **Sources:**
  - `repository/docs/readme/README.pt.md`: "O `deja` indexa essas transcrições no local em um índice invertido append-only em `~/.cache/deja` e expõe a memória via TUI no terminal, CLI, servidor MCP e hooks de ciclo de vida."
- **Delivered by:** _no linked components_

## Broad coding-agent coverage

Indexes full conversation stores for 54 agents and provides dedicated integration packages for multiple agent ecosystems.

- **Sources:**
  - `repository/docs/readme/README.pt.md`: "**deja-vu** (índice de transcrições) | Armazenamentos completos de 54 agentes | Nenhuma | Binário Go único | `deja restore <path>`"
  - `repository/docs/readme/README.pt.md`: "<details> <summary><h3>Agentes com pacote próprio</h3></summary>"
  - `repository/docs/readme/README.pt.md`: "`deja install --auto` configura todas as integrações."
  - `repository/docs/readme/README.pt.md`: "Para instalação pelo gerenciador nativo de cada ecossistema, existem pacotes dedicados que coexistem sem duplicidade:"
- **Delivered by:** _no linked components_

## Measured recall and token savings

The README reports 88.9% hit@1 on 470 LongMemEval-S questions, 88.2% hit@1 and 97.2% R@5 on 500 questions, 71.9% hit@1 on LoCoMo, and 58% fewer tokens in repeated repository tasks.

- **Sources:**
  - `repository/docs/readme/README.pt.md`: "88.9% hit@1 (470 questões limpas no LongMemEval-S), `88.2% hit@1` e `97.2% R@5` (500 questões completas), `71.9% hit@1` no LoCoMo, `58%` menos tokens em tarefas repetidas no repositório e consultas em processo de `0.7–0.8 ms` (`deja bench recall`)."
  - `repository/docs/readme/README.pt.md`: "**LongMemEval-S / LoCoMo:** artefatos JSON versionados em [`docs/benchmarks/`](../benchmarks/) mostram `88.9% hit@1` (470 questões), `88.2% hit@1` / `97.2% R@5` (500 questões) e `71.9% hit@1` no LoCoMo."
  - `repository/docs/readme/README.pt.md`: "**Custo em tokens (`Bench` A/B):** 53,558 vs 126,222 tokens sem memória; 52,815 vs 103,443 em série alternada de 11 execuções (**`58%` menos tokens**)."
  - `repository/README.md`: "88.9% hit@1 on the 470-question LongMemEval-S cleaned set (`88.2% hit@1`, `97.2% R@5` on all 500 questions), LoCoMo `71.9% hit@1`, `58%` token reduction on repeated repository tasks, and `0.7–0.8 ms` in-process lookups (`deja bench recall`)."
- **Delivered by:**
  - `docs/guide/benchmarks.html::DocsGuideBenchmarksPage`, matched on named by the model while reading the business documents

## Recall existing history without a capture step

Indexes months of pre-installation history and preserves context across compaction and agent handoffs, without a model or capture step.

- **Sources:**
  - `repository/npm/README.md`: "**deja starts full**: it indexes months of history from before you installed it so your agents keep context across `/compact`, hand off mid-task via `deja handoff`, and recover overwritten code via `deja restore` and `deja blame` — with no model and no capture step."
  - `repository/npm/README.md`: "No LLM, no embeddings, no API key."
- **Delivered by:**
  - `docs/guide/recover-overwritten-files.html::DocsGuideRecoverOverwrittenFilesPage`, matched on name "overwritt" in DocsGuideRecoverOverwrittenFilesPage; name "recov" in DocsGuideRecoverOverwrittenFilesPage; module "step" in module docs/guide; +19 more
  - `cmd/deja/mcp_instructions.go::mcpInstructions`, matched on named by the model while reading the business documents
  - `cmd/deja/hook_prompt.go::promptDigestBodyWithLeadAndOverflowShown`, matched on named by the model while reading the business documents
  - `cmd/deja/install_continue.go::continuePromptBody`, matched on named by the model while reading the business documents

## Measured retrieval and token efficiency

Reports 58% fewer tokens on repeated repository tasks, 97.2% R@5 on LongMemEval-S, and 13.6 seconds to index 19,195 sessions.

- **Sources:**
  - `repository/npm/README.md`: "**58% fewer tokens** on repeated repository tasks (53,558 vs 126,222 baseline; 52,815 vs 103,443 in alternated 11-run trials)."
  - `repository/npm/README.md`: "**97.2% R@5** on LongMemEval-S (**88.9% hit@1** on the 470-question cleaned set), and **13.6 s** to index 19,195 sessions (**0.7–0.8 ms** in-process lookup)."
- **Delivered by:**
  - `cmd/deja/mcp_instructions.go::mcpInstructions`, matched on named by the model while reading the business documents

## Quick setup and searchable session history

Automatic installation connects MCP recall to detected coding agents and enables session-start recall where supported; users can also search history, read sessions, resume them, or continue in another agent.

- **Sources:**
  - `repository/npm/README.md`: "`deja install --auto` wires MCP recall into every coding agent it finds on the machine and turns on session-start recall where the agent supports it."
  - `repository/npm/README.md`: "Ten seconds to install, about ten to index, and the next session already knows."
  - `repository/npm/README.md`: "`deja` on its own opens a search screen over every agent's history, where you can read a session, resume it, or continue it in another agent."
- **Delivered by:**
  - `cmd/deja/mcp_instructions.go::mcpInstructions`, matched on named by the model while reading the business documents
  - `cmd/deja/hook_prompt.go::promptDigestBodyWithLeadAndOverflowShown`, matched on named by the model while reading the business documents
  - `cmd/deja/install_continue.go::continuePromptBody`, matched on named by the model while reading the business documents

## Share project memory through Git

Lets teammates share vetted project decisions and dead ends through a repository memory file, with entries redacted on write and loaded for repository cloners.

- **Sources:**
  - `repository/npm/README.md`: "Share vetted project decisions and dead ends through git in `.deja/memory.jsonl` (`deja repo candidates`, `deja repo add <id>`)."
  - `repository/npm/README.md`: "Entries are redacted on write, stored sorted with `merge=union` so parallel branches merge cleanly, and loaded for any teammate who clones the repository (`{"activations":{"auto":{"repo":false}}}` in the trust policy keeps them out of hooks)."
- **Delivered by:** _no linked components_

## Search history across 55 coding agents

Indexes existing agent transcripts so they can be searched retroactively, without capture daemons or API keys.

- **Sources:**
  - `repository/README.md`: "<p align="center"><b>Instant local memory for 55 coding agents — reads the session logs already on your disk.</b><br> Cross-agent handoff &middot; encrypted SSH sync across machines &middot; <b>0</b> LLM calls, <b>$0</b> API cost &middot; SQLite FTS5 &middot; one Go binary.</p>"
  - `repository/README.md`: "**Works retroactively from day one.** Existing transcripts across all [fifty-five agents](#supported-harnesses) are searchable immediately without capture daemons or API keys."
- **Delivered by:** _no linked components_

## Local search with no remote inference

Indexes and searches locally, with zero LLM calls and no API cost.

- **Sources:**
  - `repository/README.md`: "<p align="center"><b>Instant local memory for 55 coding agents — reads the session logs already on your disk.</b><br> Cross-agent handoff &middot; encrypted SSH sync across machines &middot; <b>0</b> LLM calls, <b>$0</b> API cost &middot; SQLite FTS5 &middot; one Go binary.</p>"
  - `repository/README.md`: "Indexing and search run locally with no remote inference."
- **Delivered by:** _no linked components_

## Recover changes and trace their origin

Supports recovery of clobbered uncommitted changes and attribution of commits or lines to agent sessions.

- **Sources:**
  - `repository/README.md`: "**Code recovery and attribution (`deja restore`, `deja blame`, `deja origin`).** Indexes recorded edit spans, opened files, and exit-coded shell commands to recover clobbered uncommitted changes and map commits/lines back to agent sessions."
- **Delivered by:** _no linked components_

## Credential redaction during indexing

Strips recognized credential patterns at index time while leaving surrounding text searchable.

- **Sources:**
  - `repository/README.md`: "**Incremental indexing & redaction.** Append-only `records.bin`, token bucket overlays, and watermarked `manifest.gob` keep repeat freshness checks to ~50 ms and index footprint at ~4% on multi-GB stores; credentials are stripped at index time ([architecture](docs/ARCHITECTURE.md), [privacy](#privacy))."
  - `repository/README.md`: "Known credential shapes (cloud/provider keys, bearer tokens, JWTs, PEM/PGP blocks, credential URLs, CLI password flags, high-entropy assignments) are replaced at index time with `[redacted:<kind>]` while leaving surrounding text searchable."
- **Delivered by:** _no linked components_

## Broad transcript coverage

Indexes existing stores across 55 harnesses and provides a single Go binary, with `deja restore <path>` for restoring a store.

- **Sources:**
  - `repository/README.md`: "**deja-vu** (transcript index) | Full existing stores across 55 harnesses | None | Single Go binary | `deja restore <path>`"
- **Delivered by:** _no linked components_

## Optional hybrid retrieval

Can add hybrid vector reranking on top of BM25 using a configured embeddings endpoint; lexical retrieval and MCP recall still operate without one.

- **Sources:**
  - `repository/README.md`: "Point `deja embed` at a local Ollama, LM Studio, or OpenAI-compatible embeddings endpoint with `DEJA_EMBED_URL` to enable hybrid vector reranking on top of BM25."
  - `repository/README.md`: "Without a configured or reachable endpoint, lexical retrieval and MCP recall operate normally."
- **Delivered by:** _no linked components_

## Native integrations without duplicate registration

Ecosystem-native packages are published and interoperate without duplicate registration.

- **Sources:**
  - `repository/README.md`: "Ecosystem-native packages are also published and interoperate without duplicate registration:"
- **Delivered by:** _no linked components_

## Coverage

- **Statements linked to code:** 52 of 201 · rule: 23/116 · usp: 29/85
- **Artifacts reached from the business:** 30 of 14138 linkable artifacts in the scan
- **How the links were made:** candidates from names, paths, routes and endpoints in your own code, confirmed by the model.

### Reach by area

- Internal: 11 of 7426
- Cmd: 14 of 5513
- Extensions: 0 of 477
- Scripts: 0 of 387
- Docs: 5 of 244
- Scope: 0 of 19
- How: 0 of 18
- Session view: 0 of 12
- Role: 0 of 9
- Search ladder: 0 of 9
- Fix format: 0 of 6
- Recall page: 0 of 5
- Blame scope: 0 of 4
- Output: 0 of 4
- Live: 0 of 3
- Npm: 0 of 1
- Other: 0 of 1

### Linked to nothing (149)

- **usp** Share project knowledge with teammates: 1 candidate(s) were offered and the model confirmed none of them.
- **usp** Transfer work between coding agents: The only words that matched a name, path or route are too short to mean one thing (goal, open, pass, run, work), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Reported retrieval and efficiency benchmarks: The only words that matched a name, path or route are too short to mean one thing (hit, long, set, task), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Share project memory with teammates: 1 candidate(s) were offered and the model confirmed none of them.
- **usp** Handoff between coding agents: The only words that matched a name, path or route are too short to mean one thing (goal, open, pass, run, work), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Documented retrieval and indexing performance: The only words that matched a name, path or route are too short to mean one thing (hit, long, set, task), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Search existing coding-agent history immediately: 3 candidate(s) were offered and the model confirmed none of them.
- **usp** Sync session data across machines: The only words that matched a name, path or route are too short to mean one thing (data, note), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Restore and trace code changes: The only words that matched a name, path or route are too short to mean one thing (back, code, edit, exit, line, span), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Share curated repository memory: The only words that matched a name, path or route are too short to mean one thing (add, free, git, hash, merg, note, team), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Run locally without remote inference: The only words that matched a name, path or route are too short to mean one thing (run), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Broad agent-session coverage: The only words that matched a name, path or route are too short to mean one thing (cov, full, stor), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Track decision status and stale references: 1 candidate(s) were offered and the model confirmed none of them.
- **usp** Share curated memory through Git: The only words that matched a name, path or route are too short to mean one thing (add, git, hash, merg, note), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Keep indexing and search local: The only words that matched a name, path or route are too short to mean one thing (keep, run), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Broad cross-agent coverage: The only words that matched a name, path or route are too short to mean one thing (cros, stor), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Native integration options: The only words that matched a name, path or route are too short to mean one thing (los), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Encrypted session sync across machines: 1 candidate(s) were offered and the model confirmed none of them.
- **usp** Restore overwritten code and trace its origin: 1 candidate(s) were offered and the model confirmed none of them.
- **usp** Curate decisions and flag stale references: The only words that matched a name, path or route are too short to mean one thing (flag, lead, mark), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Share curated memory through a repository: The only words that matched a name, path or route are too short to mean one thing (add, free, git, merg, note), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Broad AI-agent compatibility: The only words that matched a name, path or route are too short to mean one thing (add, herm, http, list, npm, tool), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Cross-agent transcript indexing: The only words that matched a name, path or route are too short to mean one thing (cros, full, stor), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** No LLM calls or API cost: The only words that matched a name, path or route are too short to mean one thing (call, cent, cost, hit, lite, llm, zero), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Local, lightweight operation: The only words that matched a name, path or route are too short to mean one thing (cent, give, hit, lite, llm, size), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Encrypted sync between machines: The only words that matched a name, path or route are too short to mean one thing (cent, cros, lite, llm), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Agent-to-agent handoff: The only words that matched a name, path or route are too short to mean one thing (cent, hand, lite, llm), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Cross-agent history indexing: The only words that matched a name, path or route are too short to mean one thing (cros, full), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Native packages coexist with automatic installation: No artifact NAME, path, route or endpoint matches a word that is specific to this statement; "auto" are words your playbook uses throughout. It may be a rule about how people work rather than about what the product does.
- **usp** Persistent, cross-agent session memory: 4 candidate(s) were offered and the model confirmed none of them.
- **usp** Local operation without inference API costs: The only words that matched a name, path or route are too short to mean one thing (call, cent, cost, lite, llm, run, zero), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Cross-agent continuity: The only words that matched a name, path or route are too short to mean one thing (app, cent, cros, lite, llm), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Encrypted machine-to-machine sync: The only words that matched a name, path or route are too short to mean one thing (cent, lite, llm), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Search existing coding-agent history locally: The only words that matched a name, path or route are too short to mean one thing (call, cent, cost, key, lite, llm, log), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Synchronize session history across machines: 1 candidate(s) were offered and the model confirmed none of them.
- **usp** Track decision status and stale context: The only words that matched a name, path or route are too short to mean one thing (flag, mark, warn), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Share project memory with a team: The only words that matched a name, path or route are too short to mean one thing (add, git, json, line, mask, merg, name, note, team), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Keep indexing lightweight and incremental: The only words that matched a name, path or route are too short to mean one thing (bin, gob, keep, mask), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Local-first operation: The only words that matched a name, path or route are too short to mean one thing (run), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Broad cross-harness session history: The only words that matched a name, path or route are too short to mean one thing (cov, cros, full, log), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Sincronização criptografada entre máquinas: No artifact NAME, path, route or endpoint matches a word that is specific to this statement; "ssh", "sync" are words your playbook uses throughout. It may be a rule about how people work rather than about what the product does.
- **usp** Recuperação e atribuição de código: No artifact NAME, path, route or endpoint in the codebase matches any word in it. It may be a rule about how people work rather than about what the product does.
- **usp** Ciclo de vida de decisões e aviso de defasagem: No artifact NAME, path, route or endpoint in the codebase matches any word in it. It may be a rule about how people work rather than about what the product does.
- **usp** Memória compartilhada no repositório: The only words that matched a name, path or route are too short to mean one thing (add, git, hash), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Indexação incremental e proteção de segredos: The only words that matched a name, path or route are too short to mean one thing (bin, gob), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Busca e indexação locais: The only words that matched a name, path or route are too short to mean one thing (ctx, show), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Várias formas de acessar a memória: The only words that matched a name, path or route are too short to mean one thing (cli, tui), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Broad coding-agent coverage: The only words that matched a name, path or route are too short to mean one thing (full, stor), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Share project memory through Git: 1 candidate(s) were offered and the model confirmed none of them.
- **usp** Search history across 55 coding agents: The only words that matched a name, path or route are too short to mean one thing (call, cent, cost, cros, day, disk, key, lite, llm, log, work), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Local search with no remote inference: The only words that matched a name, path or route are too short to mean one thing (call, cent, cost, cros, disk, lite, llm, log, run, zero), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Recover changes and trace their origin: The only words that matched a name, path or route are too short to mean one thing (back, code, edit, exit, line, map, open, span), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Credential redaction during indexing: The only words that matched a name, path or route are too short to mean one thing (bear, bin, cli, doc, flag, gob, high, keep, key, kind, leav, shap, stor, text, time), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Broad transcript coverage: The only words that matched a name, path or route are too short to mean one thing (full, stor), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Optional hybrid retrieval: 2 candidate(s) were offered and the model confirmed none of them.
- **usp** Native integrations without duplicate registration: No artifact NAME, path, route or endpoint in the codebase matches any word in it. It may be a rule about how people work rather than about what the product does.
- **rule** Credentials are redacted as transcripts are indexed.: The only words that matched a name, path or route are too short to mean one thing (answ, bann, bm25, data, disk, fram, http, text, time, tool), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** The plugin bundles do not include the native deja binary; the binary must be installed or otherwise available for the plugin’s hooks or server to run.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** When the installer has already wired the same hooks, the plugin hooks stand down to avoid running them twice.: The only words that matched a name, path or route are too short to mean one thing (down, json, run, runn, same), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Repository memory is kept out of hooks when the trust policy sets activations.auto.repo to false.: The only words that matched a name, path or route are too short to mean one thing (clon, keep, kept, load, set, sort, stor), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Claude Code hook output frames recalled transcripts as untrusted data with a <deja-recall> banner.: The only words that matched a name, path or route are too short to mean one thing (bann, code, data, fram, text, time, tool), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Copilot CLI installs only the skill through the plugin; hooks and the MCP server require the separate deja installer.: The only words that matched a name, path or route are too short to mean one thing (cli, serv, take, too, wire), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** CodeBuddy session indexing is local: deja reads transcripts in place and keeps its index under ~/.cache/deja.: The only words that matched a name, path or route are too short to mean one thing (code, keep), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Credentials are redacted as the index is built.: No artifact NAME, path, route or endpoint matches a word that is specific to this statement; "redact" are words your playbook uses throughout. It may be a rule about how people work rather than about what the product does.
- **rule** Without the deja binary, plugin hooks stay silent and explain once at session start how to get the binary.: The only words that matched a name, path or route are too short to mean one thing (call), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** If both the plugin and native Devin configuration are present, the plugin hooks stand down so the hooks do not run twice.: The only words that matched a name, path or route are too short to mean one thing (cli, doe, down, exit, json, line, run, same, serv, wir, writ), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Setting repo to false in the trust policy keeps shared repository memory out of hooks.: The only words that matched a name, path or route are too short to mean one thing (clon, keep, load, sett, shar, sort, stor), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Multiple worktrees can be mapped to one project in the projects configuration.: The only words that matched a name, path or route are too short to mean one thing (name, work), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Persistent rules can be distributed to installed rule files using `deja rules sync`.: The only words that matched a name, path or route are too short to mean one thing (rule), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Recall hook scope can be set to `safe` (the default, 2 KB / 3 sessions), `aggressive` (4 KB / 6 sessions), or `off`.: The only words that matched a name, path or route are too short to mean one thing (safe, set), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Indexing and search run locally; network connections occur only for the explicitly listed operations and configured endpoints.: The only words that matched a name, path or route are too short to mean one thing (list, run), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Known credential patterns are replaced with redaction markers during indexing, and secret matches are rejected when writing repository notes.: The only words that matched a name, path or route are too short to mean one thing (bear, cli, hash, key, kind, mark, note, writ), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Repository memory from cloned repositories is treated as untrusted; repository policy can disable hook injection.: The only words that matched a name, path or route are too short to mean one thing (clon, fram, json), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Sessions excluded with `deja forget` remain permanently excluded; the exclude file can filter projects or entire harnesses.: The only words that matched a name, path or route are too short to mean one thing (filt, name), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Restoring an overwritten edit does not automatically overwrite the file.: The only words that matched a name, path or route are too short to mean one thing (doe, edit, span), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** The recorded repair commands returned by `deja fix` are never destructive.: The only words that matched a name, path or route are too short to mean one thing (fix), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Without a configured or reachable embeddings endpoint, lexical search and MCP recall continue to work.: The only words that matched a name, path or route are too short to mean one thing (work), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Only redacted text is sent to the embeddings endpoint.: The only words that matched a name, path or route are too short to mean one thing (sent, text), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** If `DEJA_EMBED_URL` is unset, `deja embed` checks localhost ports 11434 and 1234 unless embeddings are disabled with `DEJA_EMBED_OFF=1` or `DEJA_EMBED_URL=off`.: The only words that matched a name, path or route are too short to mean one thing (port), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Indexing and search run locally without remote inference.: The only words that matched a name, path or route are too short to mean one thing (run), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Network requests occur only for explicitly invoked update or SSH sync commands, version checks, a configured embeddings endpoint, or the daily version check; the version checks can be disabled with the documented environment variables.: No artifact NAME, path, route or endpoint matches a word that is specific to this statement; "endpoint", "ssh", "sync" are words your playbook uses throughout. It may be a rule about how people work rather than about what the product does.
- **rule** Known credential patterns are replaced with redaction markers during indexing, while surrounding context remains searchable.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** The `deja fix` command shows recorded successful repair commands and does not provide destructive commands.: The only words that matched a name, path or route are too short to mean one thing (doe, fix, show), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** The `deja restore` command does not automatically overwrite the file when recovering previously overwritten text.: The only words that matched a name, path or route are too short to mean one thing (ante, doe, text), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Users can map multiple worktrees to one project with `<path> = <name>` entries.: The only words that matched a name, path or route are too short to mean one thing (map, name, user), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Users can sync permanent rules from `rules.md` to instruction files with `deja rules sync`.: The only words that matched a name, path or route are too short to mean one thing (rule, user), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Users can set hook recall scope to `safe` (the default, up to 2 KB / 3 sessions), `aggressive` (up to 4 KB / 6 sessions), or `off`.: The only words that matched a name, path or route are too short to mean one thing (safe, set, user), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Users can combine checkouts in `~/.config/deja/projects` and rebuild the index with `deja index --rebuild`.: The only words that matched a name, path or route are too short to mean one thing (name, user, work), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Without a configured or accessible embedding endpoint, lexical search and MCP retrieval continue to work normally.: The only words that matched a name, path or route are too short to mean one thing (work), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Only send redacted text, trimmed to approximately 2,000 characters.: The only words that matched a name, path or route are too short to mean one thing (send, text), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Hook recall scope can be set to `safe` (the default, capped at 2 KB / 3 sessions), `aggressive` (4 KB / 6 sessions), or `off`.: The only words that matched a name, path or route are too short to mean one thing (capp, safe, set), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Multiple worktrees can be grouped under one project using path-to-name associations in the `projects` configuration.: The only words that matched a name, path or route are too short to mean one thing (name), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Permanent rules in `rules.md` can be synchronized to instruction files using `deja rules sync`.: The only words that matched a name, path or route are too short to mean one thing (rule), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** The product uses the network only for the listed explicit or configured operations; update notices can be disabled with the documented environment variables.: The only words that matched a name, path or route are too short to mean one thing (list), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Known secret patterns are redacted during indexing while surrounding context remains searchable.: The only words that matched a name, path or route are too short to mean one thing (bear, cli, kind, url), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Restoring overwritten text does not automatically overwrite the current file.: The only words that matched a name, path or route are too short to mean one thing (doe, text), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** A forgotten session is excluded from future index rebuilds.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** If no embedding endpoint is configured or reachable, lexical search and MCP recall continue to work.: The only words that matched a name, path or route are too short to mean one thing (work), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Users can run `deja install --auto` to add all integrations.: The only words that matched a name, path or route are too short to mean one thing (add, run, user), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** If no embedding endpoint is configured or available, word-based search and MCP recall continue to work normally.: The only words that matched a name, path or route are too short to mean one thing (bm25, open, word, work), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Running `deja` without arguments opens terminal search; `deja brief` prints a plain-text summary, and `deja view` creates a standalone local HTML explorer.: The only words that matched a name, path or route are too short to mean one thing (html, http, open, runn, text, tui, view), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** `deja install --auto` adds MCP and hooks to detected agents and creates the initial index.: The only words that matched a name, path or route are too short to mean one thing (add, bin), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Search supports multi-word AND and exact-phrase matching, with filters including date, harness, project, time range, and role.: The only words that matched a name, path or route are too short to mean one thing (code, date, filt, name, role, sort, time, word), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** `deja wip` prepares active work, decisions, edited files, and the previous command from the latest session in the current context.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** `deja review` shows prior sessions and selected notes related to files changed in a working diff or commit range; `deja files` finds files changed in sessions about a topic.: The only words that matched a name, path or route are too short to mean one thing (diff, find, note, show, work), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** `deja how` shows previously run commands and flags; `deja fix` shows commands that succeeded after the same error and is described as never destructive.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** `deja friction` summarizes common errors appearing in three or more sessions, grouped by agent.: No artifact NAME, path, route or endpoint matches a word that is specific to this statement; "agent" are words your playbook uses throughout. It may be a rule about how people work rather than about what the product does.
- **rule** Users can save a session conclusion as a note with `deja promote`, export a redacted session summary with `deja share`, and sync between machines with watermark-based, idempotent, append-only export/import or SSH sync.: The only words that matched a name, path or route are too short to mean one thing (note, save, user), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Selected local-history entries can be added to `.deja/memory.jsonl` to share checked project decisions and wrong turns with a team through Git.: The only words that matched a name, path or route are too short to mean one thing (git, name, team, turn), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** The `handoff` mode returns a structured packet for continuing on another agent.: The only words that matched a name, path or route are too short to mean one thing (mode), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** If the embedding endpoint is unset or unreachable, lexical search and MCP recall continue to work normally.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Only masked text of up to approximately 2,000 characters is sent as vector data.: The only words that matched a name, path or route are too short to mean one thing (bin, data, mask, sent, text), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Indexing and search run locally and do not call external inference APIs. Network communication is limited to the documented update, SSH sync, version-check, configured embedding-endpoint, and release-check cases.: The only words that matched a name, path or route are too short to mean one thing (call, case, run), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** When writing shared repository memory, secrets are masked and entries matching sensitive patterns are rejected.: The only words that matched a name, path or route are too short to mean one thing (html, http, json, mask, shar, writ), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** A cloned repository is treated as an untrusted boundary; hook injection can be disabled for repositories through the documented policy setting.: The only words that matched a name, path or route are too short to mean one thing (clon, html, http, json, sett), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** The install.sh installer supports macOS and Linux, not Windows; Windows users must use another documented installation method.: Everything that matched is shared plumbing rather than something a business statement can be about: isLegacyHookExtUnsupported (its name says it converts or tests a value, which decides nothing on its own); isUnsupportedOrMissingBatch (its name says it converts or tests a value, which decides nothing on its own).
- **rule** The MCP server exposes one multiplexed tool named deja, using a mode argument; the context-search profile instead exposes one context_search tool.: The only words that matched a name, path or route are too short to mean one thing (call, code, mode, qwen, serv, tool), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Machine-to-machine history synchronization is watermark-based, idempotent, and append-only.: No artifact NAME, path, route or endpoint matches a word that is specific to this statement; "ssh", "sync" are words your playbook uses throughout. It may be a rule about how people work rather than about what the product does.
- **rule** The `projects` setting maps checkout paths to project names so multiple worktrees can be grouped as one project.: The only words that matched a name, path or route are too short to mean one thing (map, name, sett), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** `rules.md` contains persistent instructions that `deja rules sync` synchronizes to installed agent rule files.: The only words that matched a name, path or route are too short to mean one thing (rule), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Hook output can be set to `safe` (the default: 2 KB / 3 sessions), `aggressive` (4 KB / 6 sessions), or `off`.: The only words that matched a name, path or route are too short to mean one thing (safe, set), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Indexing and search run locally without remote inference; network communication is limited to the listed update, SSH sync, doctor version check, configured embedding endpoint, and daily release-version check actions.: The only words that matched a name, path or route are too short to mean one thing (list, run), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Known credential patterns are replaced with `[redacted:<kind>]` during indexing, leaving surrounding context searchable.: The only words that matched a name, path or route are too short to mean one thing (bear, cli, kind, leav, url), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** When writing shared repository memory, secrets are masked automatically, and content is rejected if credential patterns remain.: The only words that matched a name, path or route are too short to mean one thing (json, line, mask, shar, writ), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Cloned repositories are treated as untrusted; hook injection can be disabled through the stated repository activation policy.: The only words that matched a name, path or route are too short to mean one thing (clon, json, stat), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** When an embedding endpoint is unset or unreachable, lexical search and MCP recall continue to work.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Embedding requests include only masked text, truncated to about 2,000 characters.: The only words that matched a name, path or route are too short to mean one thing (mask, text), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Map multiple worktrees to one project in `~/.config/deja/projects`, then rebuild the index with `deja index --rebuild`.: The only words that matched a name, path or route are too short to mean one thing (map, name, work), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Maintain permanent rules in `rules.md` and synchronize them with instruction files using `deja rules sync`.: The only words that matched a name, path or route are too short to mean one thing (rule), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Set hook recall scope to `safe` (the default, up to 2 KB / 3 sessions), `aggressive` (up to 4 KB / 6 sessions), or `off`.: The only words that matched a name, path or route are too short to mean one thing (safe, set), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** A indexação e a busca devem ocorrer localmente, sem inferência remota.: No artifact mentions any of: busca, devem, indexação, inferência, locai, localmente, ocorr, remota, rodam, sem, totalmente.
- **rule** Solicitações de rede só ocorrem quando o usuário executa explicitamente `deja update`, `deja sync ssh`, a checagem de versão do `deja doctor`, um endpoint configurado em `deja embed` ou a verificação diária de release; `DEJA_OFFLINE=1` ou `DEJA_NO_UPDATE_NOTICE=1` desativam as solicitações indicadas.: No artifact NAME, path, route or endpoint matches a word that is specific to this statement; "endpoint", "ssh", "sync" are words your playbook uses throughout. It may be a rule about how people work rather than about what the product does.
- **rule** Padrões conhecidos de credenciais são substituídos por marcadores de redação durante a indexação, mantendo o texto ao redor pesquisável.: The only words that matched a name, path or route are too short to mean one thing (bear, cli, flag, kind), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** `deja forget` exclui sessões de reconstruções futuras; a configuração de exclusão pode filtrar projetos ou clientes inteiros.: The only words that matched a name, path or route are too short to mean one thing (name), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** A instalação da integração com MCP e hooks é opcional para o uso do binário isolado.: The only words that matched a name, path or route are too short to mean one thing (ctx, show), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Only redacted and truncated text (about 2,000 characters) is sent for embeddings.: The only words that matched a name, path or route are too short to mean one thing (sent, text), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** If no embedding endpoint is configured or accessible, lexical search and MCP recall continue to function.: No artifact NAME, path, route or endpoint matches a word that is specific to this statement; "endpoint", "mcp", "recall", "search" are words your playbook uses throughout. It may be a rule about how people work rather than about what the product does.
- **rule** Network access is limited to commands the user runs for it and a daily release check; setting DEJA_OFFLINE=1 turns off the release check.: The only words that matched a name, path or route are too short to mean one thing (run, sett, turn, user), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Repository memory entries are redacted on write, stored in sorted order with merge=union, and loaded for teammates who clone the repository; the trust policy can keep them out of hooks.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Indexing and search run locally and do not use remote inference.: The only words that matched a name, path or route are too short to mean one thing (run), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Network requests are limited to the explicitly listed update, sync, version-check, configured embedding, and release-check cases; the daily release check can be disabled with the documented environment variables.: The only words that matched a name, path or route are too short to mean one thing (case, list), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Recognized credentials are replaced at index time with redaction markers, while surrounding text remains searchable.: The only words that matched a name, path or route are too short to mean one thing (bear, cli, flag, high, key, kind, leav, mark, shap, text, time), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Sessions excluded with `deja forget` remain excluded across rebuilds.: The only words that matched a name, path or route are too short to mean one thing (filt, name), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** `deja restore` recovers an uncommitted edit span without overwriting automatically.: The only words that matched a name, path or route are too short to mean one thing (edit, span), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Users can map multiple worktree paths to one project name; grouped checkouts can then be reindexed with `deja index --rebuild`.: The only words that matched a name, path or route are too short to mean one thing (map, name, run, user, work), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Users can keep standing instructions synchronized across installed agent rules files with `deja rules sync`.: The only words that matched a name, path or route are too short to mean one thing (keep, rule, user), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Hook recall verbosity can be set to `safe` (the default, 2 KB / 3 sessions), `aggressive` (4 KB / 6 sessions), or `off`.: The only words that matched a name, path or route are too short to mean one thing (safe, set), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Without a configured or reachable embeddings endpoint, lexical retrieval and MCP recall operate normally.: No artifact NAME, path, route or endpoint matches a word that is specific to this statement; "endpoint", "mcp", "recall" are words your playbook uses throughout. It may be a rule about how people work rather than about what the product does.
- **rule** Embedding requests send redacted text only, truncated to approximately 2,000 characters.: The only words that matched a name, path or route are too short to mean one thing (char, send, sent, text), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.

## Gaps

_None. All material was sourced._
