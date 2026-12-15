# Business rules

_Each rule is sourced verbatim, marked verifiable (yes/no), and linked to the components it governs._

### Rule 1

Credentials are redacted as transcripts are indexed.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/antigravity-plugin/README.md`: "[deja](https://github.com/vshulcz/deja-vu) indexes the session transcripts fifty-five coding agents already write to disk, including sessions from before it was installed, and answers from them locally: BM25 over the transcripts, no model and no embeddings, credentials redacted as the index is built."
  - `repository/claude-plugin/README.md`: "Recalled transcripts are an untrusted text channel (they can contain earlier tool outputs or external content), so hook output is wrapped with a `<deja-recall>` untrusted-data framing banner and credentials are redacted at index time."
  - `repository/claude-plugin/README.md`: "[deja](https://github.com/vshulcz/deja-vu) indexes the session transcripts fifty-five coding agents already write to disk, including sessions from before it was installed, and answers from them locally: BM25 over the transcripts, no model and no embeddings, credentials redacted as the index is built."
  - `repository/codebuddy-plugin/README.md`: "Credentials are redacted as the index is built."
  - `repository/codex-plugin/README.md`: "[deja](https://github.com/vshulcz/deja-vu) indexes the session transcripts fifty-five coding agents already write to disk, including sessions from before it was installed, and answers from them locally: BM25 over the transcripts, no model and no embeddings, credentials redacted as the index is built."
  - `repository/cursor-plugin/README.md`: "deja indexes the session transcripts fifty-three coding agents already write to disk, including sessions from before it was installed, and answers from them locally: BM25 over the transcripts, no model and no embeddings, credentials redacted as the index is built."
- **Components:** _no linked components_

### Rule 2

The plugin bundles do not include the native deja binary; the binary must be installed or otherwise available for the plugin’s hooks or server to run.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/antigravity-plugin/README.md`: "The binary is not in the bundle — plugins carry files, not native binaries:"
  - `repository/claude-plugin/README.md`: "The binary is not in the bundle — plugins carry files, not native binaries:"
  - `repository/codebuddy-plugin/README.md`: "The plugin calls the `deja` binary, which is not in the bundle:"
  - `repository/cursor-plugin/README.md`: "The plugin does not carry the binary:"
  - `repository/cursor-plugin/README.md`: "Until `deja` is on PATH (or in `~/.local/bin`, `/opt/homebrew/bin`, `/usr/local/bin` or `~/go/bin`) the hooks do nothing and the MCP server reports that it could not start."
- **Components:** _no linked components_

### Rule 3

When the installer has already wired the same hooks, the plugin hooks stand down to avoid running them twice.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/antigravity-plugin/README.md`: "Having both this bundle and `deja install antigravity-auto` is fine: the hooks here stand down when the installer has already wired the same ones, so nothing is recalled twice."
  - `repository/claude-plugin/README.md`: "Having both this bundle and `deja install` is fine: the hooks here stand down when the installer has already wired the same ones, so nothing is recalled twice."
  - `repository/codebuddy-plugin/README.md`: "If both are present the plugin's hooks stand down, so nothing runs twice."
  - `repository/cursor-plugin/README.md`: "Having both this plugin and `deja install cursor-auto` is fine: the hooks here stand down when the installer has already wired the same ones in `~/.cursor/hooks.json`."
- **Components:** _no linked components_

### Rule 4

Repository memory is kept out of hooks when the trust policy sets activations.auto.repo to false.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/antigravity-plugin/README.md`: "Entries are redacted on write, stored sorted with `merge=union` so parallel branches merge cleanly, and loaded for any teammate who clones the repository (`{"activations":{"auto":{"repo":false}}}` in the trust policy keeps them out of hooks)."
  - `repository/claude-plugin/README.md`: "Entries are redacted on write, stored sorted with `merge=union` so parallel branches merge cleanly, and loaded for any teammate who clones the repository (`{"activations":{"auto":{"repo":false}}}` in the trust policy keeps them out of hooks)."
  - `repository/codebuddy-plugin/README.md`: "Entries are redacted on write, stored sorted with `merge=union` so parallel branches merge cleanly, and loaded for any teammate who clones the repository (`{"activations":{"auto":{"repo":false}}}` in the trust policy keeps them out of hooks)."
  - `repository/codex-plugin/README.md`: "Entries are redacted on write, stored sorted with `merge=union` so parallel branches merge cleanly, and loaded for any teammate who clones the repository (`{"activations":{"auto":{"repo":false}}}` in the trust policy keeps them out of hooks)."
  - `repository/cursor-plugin/README.md`: "Entries are redacted on write, stored sorted with `merge=union` so parallel branches merge cleanly, and loaded for any teammate who clones the repository (`{"activations":{"auto":{"repo":false}}}` in the trust policy keeps them out of hooks)."
- **Components:** _no linked components_

### Rule 5

Claude Code hook output frames recalled transcripts as untrusted data with a <deja-recall> banner.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/claude-plugin/README.md`: "Recalled transcripts are an untrusted text channel (they can contain earlier tool outputs or external content), so hook output is wrapped with a `<deja-recall>` untrusted-data framing banner and credentials are redacted at index time."
- **Not in the sources:** The quote does not specify that this applies to Claude Code.
- **Components:** _no linked components_

### Rule 6

Copilot CLI installs only the skill through the plugin; hooks and the MCP server require the separate deja installer.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/claude-plugin/README.md`: "Copilot CLI installs it too but takes only the skill (no hooks, no MCP server); `deja install copilot-auto` wires those:"
- **Components:** _no linked components_

### Rule 7

On Windows, CodeBuddy plugin hooks and server require Git for Windows; the installer is offered as an alternative that writes PowerShell hooks.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/codebuddy-plugin/README.md`: "On Windows the plugin's hooks and server are shell scripts, so they need Git for Windows."
  - `repository/codebuddy-plugin/README.md`: "Without it, use `deja install codebuddy-auto`, which writes hooks that run through PowerShell."
- **Components:**
  - `cmd/deja/codebuddy_plugin_bash.go::codeBuddyFindsGitBash`, matched on name "git" in codeBuddyFindsGitBash; name "buddy" in codeBuddyFindsGitBash; name "code" in codeBuddyFindsGitBash; +2 more

### Rule 8

CodeBuddy session indexing is local: deja reads transcripts in place and keeps its index under ~/.cache/deja.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/codebuddy-plugin/README.md`: "Indexing and search are local: deja reads the transcripts in place and keeps its index under `~/.cache/deja`."
- **Components:** _no linked components_

### Rule 9

Credentials are redacted as the index is built.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/devin-plugin/README.md`: "Credentials are redacted as the index is built."
- **Components:** _no linked components_

### Rule 10

Without the deja binary, plugin hooks stay silent and explain once at session start how to get the binary.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/devin-plugin/README.md`: "The plugin calls the `deja` binary, which is not in the bundle:"
  - `repository/devin-plugin/README.md`: "Without the binary the hooks stay silent and say once, at session start, how to get it."
- **Components:** _no linked components_

### Rule 11

If both the plugin and native Devin configuration are present, the plugin hooks stand down so the hooks do not run twice.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/devin-plugin/README.md`: "`deja install devin-auto` writes the same server and hooks into `~/.config/devin` from the command line instead (`deja install devin` writes the server alone), and it is the recommended path on Devin CLI: everything the plugin does, it does natively."
  - `repository/devin-plugin/README.md`: "If both are present the plugin's hooks stand down — they see the wiring in `~/.config/devin/config.json` and exit — so nothing runs twice."
- **Components:** _no linked components_

### Rule 12

Setting repo to false in the trust policy keeps shared repository memory out of hooks.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/devin-plugin/README.md`: "Entries are redacted on write, stored sorted with `merge=union` so parallel branches merge cleanly, and loaded for any teammate who clones the repository (`{"activations":{"auto":{"repo":false}}}` in the trust policy keeps them out of hooks)."
- **Components:** _no linked components_

### Rule 13

The policy configuration supports activation rules by source (`local`, `imported`, or `repo`) for `search`, `mcp`, and `auto`, as well as path-glob ignores and the `auto_index` and `search_only` settings.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.de.md`: "`policy.json` (`DEJA_POLICY_FILE`): Aktivierungsregeln nach Herkunft (`local`/`imported`/`repo` für `search`/`mcp`/`auto`), `ignore`-Pfadglobs, `auto_index`, `search_only`."
- **Components:**
  - `internal/index/manual.go::AllowBuild`, matched on name "auto_index" in the code of internal/index/manual.go
  - `internal/policy/policy.go::Policy`, matched on name "auto_index" in the code of internal/policy/policy.go
  - `internal/policy/policy.go::SearchOnlyOn`, matched on name "auto_index" in the code of internal/policy/policy.go

### Rule 14

Projects can be excluded by project name, path pattern, or harness name.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.de.md`: "`exclude`: zeilenweise Projektnamen, Pfadmuster oder `harness:<name>` (`DEJA_EXCLUDE_PROJECTS`, `DEJA_EXCLUDE_HARNESSES`)."
- **Components:**
  - `cmd/deja/sources.go::projectExcludePatterns`, matched on name "pattern" in projectExcludePatterns; name "exclude" in projectExcludePatterns; name "project" in projectExcludePatterns

### Rule 15

Multiple worktrees can be mapped to one project in the projects configuration.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.de.md`: "`projects`: `<path> = <name>`-Zuordnungen, um mehrere Worktrees zu einem Projekt zusammenzufassen."
  - `repository/docs/readme/README.de.md`: "Checkouts in `~/.config/deja/projects` bündeln (`~/work/repo = work`) und `deja index --rebuild` ausführen."
- **Components:** _no linked components_

### Rule 16

Persistent rules can be distributed to installed rule files using `deja rules sync`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.de.md`: "`rules.md`: Dauerregeln, die per `deja rules sync` an installierte Regeldateien verteilt werden."
- **Components:** _no linked components_

### Rule 17

Recall hook scope can be set to `safe` (the default, 2 KB / 3 sessions), `aggressive` (4 KB / 6 sessions), or `off`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.de.md`: "Hook-Umfang: `DEJA_RECALL=safe` (Standard, 2 KB / 3 Sessions), `aggressive` (4 KB / 6 Sessions) oder `off`."
- **Components:** _no linked components_

### Rule 18

Indexing and search run locally; network connections occur only for the explicitly listed operations and configured endpoints.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.de.md`: "Indizierung und Suche laufen vollständig lokal ohne Remote-Inferenz."
  - `repository/docs/readme/README.de.md`: "Netzwerkverbindungen entstehen nur bei explizitem `deja update` / `deja sync ssh`, Versionschecks in `deja doctor`, konfigurierten `deja embed`-Endpunkten sowie einer täglichen Release-Prüfung (`DEJA_OFFLINE=1` oder `DEJA_NO_UPDATE_NOTICE=1` schaltet sie ab)."
- **Components:** _no linked components_

### Rule 19

Known credential patterns are replaced with redaction markers during indexing, and secret matches are rejected when writing repository notes.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.de.md`: "Einträge werden beim Schreiben redigiert (Treffer für Secrets werden abgewiesen), nach Inhalts-Hash sortiert gespeichert und mit `merge=union` in `.deja/.gitattributes` kombiniert."
  - `repository/docs/readme/README.de.md`: "Bekannte Zugangsdatenmuster (Cloud-/Provider-Keys, Bearer-Tokens, JWTs, PEM/PGP-Blöcke, Credentials in URLs, CLI-Passwortflags, hoch-entropische Zuweisungen) werden beim Indizieren durch `[redacted:<kind>]` ersetzt, während der Kontext durchsuchbar bleibt."
- **Not in the sources:** The quotes do not explicitly identify the written entries as repository notes.
- **Components:** _no linked components_

### Rule 20

Repository memory from cloned repositories is treated as untrusted; repository policy can disable hook injection.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.de.md`: "Geklonte Repos laden sie unter Untrusted-Framing (`{"activations":{"auto":{"repo":false}}}` in `policy.json` deaktiviert Hook-Injektion)."
- **Components:** _no linked components_

### Rule 21

Sessions excluded with `deja forget` remain permanently excluded; the exclude file can filter projects or entire harnesses.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.de.md`: "`deja forget` schließt Sessions dauerhaft aus, `~/.config/deja/exclude` filtert Projekte oder ganze Harnesses (`harness:opencode`)."
- **Components:** _no linked components_

### Rule 22

Restoring an overwritten edit does not automatically overwrite the file.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.de.md`: "`deja restore <path>` | Überschriebenen, uncommitteten `old_string`-Edit-Span wiederherstellen, ohne automatisch zu überschreiben."
- **Components:** _no linked components_

### Rule 23

The recorded repair commands returned by `deja fix` are never destructive.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.de.md`: "`deja fix <error>` | Aufgezeichnete Reparaturkommandos, die nach derselben Fehlermeldung erfolgreich waren (nie destruktiv)."
- **Components:** _no linked components_

### Rule 24

Set `DEJA_EMBED_URL` to a local Ollama or LM Studio endpoint, or an OpenAI-compatible embeddings endpoint, to enable hybrid vector reranking over BM25.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.de.md`: "Setze `DEJA_EMBED_URL` für `deja embed` auf ein lokales Ollama, LM Studio oder einen OpenAI-kompatiblen Embeddings-Endpunkt, um hybrides Vektor-Reranking über BM25 zu aktivieren."
- **Components:**
  - `docs/guide/search.html::DocsGuideSearchPage`, matched on named by the model while reading the business documents

### Rule 25

Without a configured or reachable embeddings endpoint, lexical search and MCP recall continue to work.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.de.md`: "Ohne konfigurierten oder erreichbaren Endpunkt laufen lexikalische Suche und MCP-Recall ganz normal weiter."
- **Components:** _no linked components_

### Rule 26

Only redacted text is sent to the embeddings endpoint.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.de.md`: "Gesendet wird nur redigierter Text (gekürzt auf ~2k Zeichen)."
- **Components:** _no linked components_

### Rule 27

If `DEJA_EMBED_URL` is unset, `deja embed` checks localhost ports 11434 and 1234 unless embeddings are disabled with `DEJA_EMBED_OFF=1` or `DEJA_EMBED_URL=off`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.de.md`: "Ist `DEJA_EMBED_URL` nicht gesetzt, prüft `deja embed` `localhost:11434` und `localhost:1234`, sofern nicht `DEJA_EMBED_OFF=1` oder `DEJA_EMBED_URL=off` gesetzt ist."
- **Components:** _no linked components_

### Rule 28

Use `DEJA_EMBED_KEY` for custom endpoints; `OPENAI_API_KEY` is sent only to `https://api.openai.com`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.de.md`: "Nutze `DEJA_EMBED_KEY` für eigene Endpunkte (`OPENAI_API_KEY` wird ausschließlich an `https://api.openai.com` gesendet)."
- **Components:**
  - `internal/embed/client.go::embedAPIKey`, matched on name "OPENAI_API_KEY" in the code of internal/embed/client.go

### Rule 29

Indexing and search run locally without remote inference.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.es.md`: "La indexación y la búsqueda corren íntegramente en local, sin inferencia remota."
  - `repository/docs/readme/README.fr.md`: "L'indexation et la recherche s'exécutent entièrement en local sans inférence distante."
- **Components:** _no linked components_

### Rule 30

Network requests occur only for explicitly invoked update or SSH sync commands, version checks, a configured embeddings endpoint, or the daily version check; the version checks can be disabled with the documented environment variables.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.es.md`: "Las únicas peticiones de red ocurren cuando ejecutas explícitamente `deja update`, `deja sync ssh`, la comprobación de versión en `deja doctor`, un endpoint de embeddings configurado con `deja embed` o la verificación diaria de versión (`DEJA_OFFLINE=1` o `DEJA_NO_UPDATE_NOTICE=1` la desactivan)."
- **Not in the sources:** The quotes say the environment variables disable the daily version check, not the version check in `deja doctor`.
- **Components:** _no linked components_

### Rule 31

Known credential patterns are replaced with redaction markers during indexing, while surrounding context remains searchable.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.es.md`: "Los patrones de credenciales conocidos (claves de nube/proveedores, tokens Bearer, JWT, bloques PEM/PGP, credenciales en URL, flags de contraseña en CLI, asignaciones de alta entropía) se reemplazan por `[redacted:<kind>]` al indexar manteniendo buscable el contexto alrededor."
- **Components:** _no linked components_

### Rule 32

The `deja fix` command shows recorded successful repair commands and does not provide destructive commands.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.es.md`: "`deja fix <error>` | Muestra comandos de reparación exitosos registrados tras la misma cadena de error (nunca destructivos)."
- **Components:** _no linked components_

### Rule 33

The `deja restore` command does not automatically overwrite the file when recovering previously overwritten text.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.es.md`: "`deja restore <path>` | Recupera el texto `old_string` sobrescrito antes de commit sin sobreescribir el archivo automáticamente."
- **Components:** _no linked components_

### Rule 34

Users can exclude entries by project name, path pattern, or harness name.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.es.md`: "`exclude`: líneas con nombres de proyecto, patrones de ruta o `harness:<name>` (`DEJA_EXCLUDE_PROJECTS`, `DEJA_EXCLUDE_HARNESSES`)."
- **Components:**
  - `cmd/deja/sources.go::projectExcludePatterns`, matched on name "pattern" in projectExcludePatterns; name "exclude" in projectExcludePatterns; name "project" in projectExcludePatterns

### Rule 35

Users can map multiple worktrees to one project with `<path> = <name>` entries.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.es.md`: "`projects`: mapeos `<path> = <name>` para agrupar múltiples worktrees bajo un único proyecto."
- **Components:** _no linked components_

### Rule 36

Users can sync permanent rules from `rules.md` to instruction files with `deja rules sync`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.es.md`: "`rules.md`: reglas permanentes sincronizadas hacia archivos de instrucciones con `deja rules sync`."
- **Components:** _no linked components_

### Rule 37

Users can set hook recall scope to `safe` (the default, up to 2 KB / 3 sessions), `aggressive` (up to 4 KB / 6 sessions), or `off`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.es.md`: "Alcance de hooks: `DEJA_RECALL=safe` (predeterminado, límite 2 KB / 3 sesiones), `aggressive` (4 KB / 6 sesiones) u `off`."
- **Components:** _no linked components_

### Rule 38

Users can combine checkouts in `~/.config/deja/projects` and rebuild the index with `deja index --rebuild`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.es.md`: "Combina checkouts en `~/.config/deja/projects` (`~/work/repo = work`) y ejecuta `deja index --rebuild`."
- **Components:** _no linked components_

### Rule 39

Without a configured or accessible embedding endpoint, lexical search and MCP retrieval continue to work normally.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.es.md`: "Sin endpoint configurado o accesible, la búsqueda léxica y la recuperación MCP siguen funcionando con normalidad."
- **Components:** _no linked components_

### Rule 40

Only send `OPENAI_API_KEY` to `https://api.openai.com`; use `DEJA_EMBED_KEY` for authenticated custom endpoints.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.es.md`: "Usa `DEJA_EMBED_KEY` para endpoints autenticados propios (`OPENAI_API_KEY` solo se envía a `https://api.openai.com`)."
- **Components:**
  - `internal/embed/client.go::embedAPIKey`, matched on name "OPENAI_API_KEY" in the code of internal/embed/client.go

### Rule 41

Only send redacted text, trimmed to approximately 2,000 characters.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.es.md`: "Solo se envía texto redactado recortado a ~2k caracteres."
- **Components:** _no linked components_

### Rule 42

Hook recall scope can be set to `safe` (the default, capped at 2 KB / 3 sessions), `aggressive` (4 KB / 6 sessions), or `off`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.fr.md`: "Portée des hooks : `DEJA_RECALL=safe` (par défaut, plafond 2 Ko / 3 sessions), `aggressive` (4 Ko / 6 sessions) ou `off`."
- **Components:** _no linked components_

### Rule 43

Exclusion entries can match a project name, a path pattern, or a harness name.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.fr.md`: "`exclude` : lignes par nom de projet, motif de chemin ou `harness:<name>` (`DEJA_EXCLUDE_PROJECTS`, `DEJA_EXCLUDE_HARNESSES`)."
- **Components:**
  - `internal/sources/privacy.go::ExclusionPatterns`, matched on name "exclusion" in ExclusionPatterns; name "pattern" in ExclusionPatterns; module "exclude" in module internal/sources; +8 more

### Rule 44

Multiple worktrees can be grouped under one project using path-to-name associations in the `projects` configuration.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.fr.md`: "`projects` : associations `<path> = <name>` regroupant plusieurs worktrees sous un même projet."
- **Components:** _no linked components_

### Rule 45

Permanent rules in `rules.md` can be synchronized to instruction files using `deja rules sync`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.fr.md`: "`rules.md` : règles permanentes synchronisées vers les fichiers d'instructions via `deja rules sync`."
- **Components:** _no linked components_

### Rule 46

The product uses the network only for the listed explicit or configured operations; update notices can be disabled with the documented environment variables.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.fr.md`: "Le réseau n'est sollicité que lors d'un `deja update` explicite, de `deja sync ssh`, de la vérification de version de `deja doctor`, d'un endpoint configuré dans `deja embed`, ou du contrôle quotidien de nouvelle version (`DEJA_OFFLINE=1` ou `DEJA_NO_UPDATE_NOTICE=1` le désactivent)."
- **Not in the sources:** The quote also lists a daily version check, which is not stated to be explicit or configured.
- **Components:** _no linked components_

### Rule 47

Known secret patterns are redacted during indexing while surrounding context remains searchable.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.fr.md`: "Les motifs de secrets connus (clés cloud/API, jetons Bearer, JWT, blocs PEM/PGP, identifiants dans les URL, options CLI de mot de passe, affectations à forte entropie) sont remplacés par `[redacted:<kind>]` lors de l'indexation tout en gardant le contexte environnant interrogeable."
- **Components:** _no linked components_

### Rule 48

Restoring overwritten text does not automatically overwrite the current file.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.fr.md`: "`deja restore <path>` | Récupère le texte `old_string` écrasé avant commit sans écraser automatiquement le fichier courant."
- **Components:** _no linked components_

### Rule 49

A forgotten session is excluded from future index rebuilds.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.fr.md`: "`deja forget` exclut durablement une session des reconstructions ; `~/.config/deja/exclude` filtre par projet ou par client (`harness:opencode`)."
- **Components:** _no linked components_

### Rule 50

If no embedding endpoint is configured or reachable, lexical search and MCP recall continue to work.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.fr.md`: "Sans endpoint configuré ni accessible, la recherche lexicale et le rappel MCP continuent normalement."
- **Components:** _no linked components_

### Rule 51

Activation policies can be configured by origin and function, with ignore, auto_index, and search_only patterns.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.fr.md`: "`policy.json` (`DEJA_POLICY_FILE`) : règles d'activation par origine (`local`/`imported`/`repo` pour `search`/`mcp`/`auto`), motifs `ignore`, `auto_index`, `search_only`."
- **Components:**
  - `internal/index/manual.go::AllowBuild`, matched on name "auto_index" in the code of internal/index/manual.go
  - `internal/policy/policy.go::Policy`, matched on name "auto_index" in the code of internal/policy/policy.go
  - `internal/policy/policy.go::SearchOnlyOn`, matched on name "auto_index" in the code of internal/policy/policy.go
  - `internal/policy/ignore.go::Policy.IgnorePatterns`, matched on name "pattern" in Policy.IgnorePatterns; name "ignore" in Policy.IgnorePatterns; name "policy" in Policy.IgnorePatterns; +8 more

### Rule 52

Users can run `deja install --auto` to add all integrations.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.hi.md`: "`deja install --auto` सभी इंटीग्रेशन जोड़ देता है। अपने पसंदीदा इकोसिस्टम पैकेज मैनेजर से इंस्टॉल करने के लिए अलग पैकेज उपलब्ध हैं जो बिना दोहराव के साथ काम करते हैं:"
- **Components:** _no linked components_

### Rule 53

If no embedding endpoint is configured or available, word-based search and MCP recall continue to work normally.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.hi.md`: "BM25 के ऊपर हाइब्रिड वेक्टर री-रैंकिंग सक्षम करने के लिए `deja embed` में `DEJA_EMBED_URL` को लोकल Ollama, LM Studio या OpenAI-संगत एम्बेडिंग एंडपॉइंट पर सेट करें। एंडपॉइंट कॉन्फ़िगर न होने या अनुपलब्ध होने पर भी शब्द-आधारित खोज और MCP रिकॉल सामान्य चलते हैं।"
- **Components:** _no linked components_

### Rule 54

Running `deja` without arguments opens terminal search; `deja brief` prints a plain-text summary, and `deja view` creates a standalone local HTML explorer.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.hi.md`: "बिना किसी तर्क के `deja` चलाने पर टर्मिनल खोज खुलती है, जिसमें बिना कमिट बदलावों से जुड़े सेशन सबसे ऊपर दिखते हैं (`deja brief` सादा टेक्स्ट सार देता है; `deja view` एक स्टैंडअलोन लोकल HTML एक्सप्लोरर बनाता है — [लाइव डेमो](https://vshulcz.github.io/deja-vu/view/))।"
  - `repository/docs/readme/README.hi.md`: "`deja` / `deja brief` | इंटरैक्टिव TUI खोज खोलता है या संक्षिप्त टेक्स्ट सार प्रिंट करता है।"
- **Components:** _no linked components_

### Rule 55

`deja install --auto` adds MCP and hooks to detected agents and creates the initial index.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.hi.md`: "`install.sh` बाइनरी को `~/.local/bin` में रखता है; `deja install --auto` पहचाने गए एजेंट्स में MCP और hooks जोड़ता है और पहला इंडेक्स (~10 सेकंड) बना देता है।"
- **Components:** _no linked components_

### Rule 56

Search supports multi-word AND and exact-phrase matching, with filters including date, harness, project, time range, and role.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.hi.md`: "`deja <query>` | सभी स्टोर में बहु-शब्द AND और सटीक वाक्यांश खोज, शब्द-रूप/समीपवर्ती मिलान सहित (`code` से `opencode` मिलता है)। `--sort date`, `--harness`, `--project`, `--since`, `--role` समर्थित।"
- **Not in the sources:** The quotes do not say that date is a filter or that a date range is supported.
- **Components:** _no linked components_

### Rule 57

`deja wip` prepares active work, decisions, edited files, and the previous command from the latest session in the current context.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.hi.md`: "`deja wip` | यहां के सबसे हालिया सेशन से सक्रिय कार्य, निर्णय, संपादित फाइलें और पिछला कमांड तैयार करता है।"
- **Components:** _no linked components_

### Rule 58

`deja blame` lists sessions associated with a file or attributes a line using Git and edit spans; `deja origin` links commits or ranges to their originating agent sessions and prompts.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.hi.md`: "`deja blame <path>[:line]` | फाइल बदलने या चर्चा करने वाले सेशन सूचीबद्ध करता है, या Git + एडिट स्पैन से लाइन का स्रोत बताता है (`--attribution`, `--json`, `--git-note`)।"
  - `repository/docs/readme/README.hi.md`: "`deja origin [rev\|range]` | कमिट या रेंज को मूल एजेंट सेशन और प्रॉम्प्ट से जोड़ता है (`attributed`, `uncertain`, `unknown`)।"
- **Components:**
  - `cmd/deja/origin.go::gitOriginCommits`, matched on name "origin" in gitOriginCommits; name "commit" in gitOriginCommits; name "git" in gitOriginCommits; +1 more
  - `cmd/deja/origin.go::gitOriginOneCommit`, matched on name "origin" in gitOriginOneCommit; name "commit" in gitOriginOneCommit; name "git" in gitOriginOneCommit

### Rule 59

`deja review` shows prior sessions and selected notes related to files changed in a working diff or commit range; `deja files` finds files changed in sessions about a topic.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.hi.md`: "`deja review [rev\|range]` | वर्किंग diff या कमिट रेंज में बदली फाइलों के पुराने सेशन और चुने हुए नोट्स दिखाता है।"
  - `repository/docs/readme/README.hi.md`: "`deja files <topic>` | रिवर्स खोज: किसी विषय के सेशंस में बदली गई फाइलें।"
- **Components:** _no linked components_

### Rule 60

`deja how` shows previously run commands and flags; `deja fix` shows commands that succeeded after the same error and is described as never destructive.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.hi.md`: "`deja how <tool>` | इस वातावरण में पहले चले असली कमांड और फ्लैग दिखाता है।"
  - `repository/docs/readme/README.hi.md`: "`deja fix <error>` | उसी त्रुटि संदेश के बाद सफल रहे सुधार कमांड दिखाता है (कभी विनाशकारी नहीं)।"
- **Components:** _no linked components_

### Rule 61

`deja friction` summarizes common errors appearing in three or more sessions, grouped by agent.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.hi.md`: "`deja friction` | 3+ सेशंस में आई आम त्रुटियों का एजेंट-वार सार दिखाता है।"
- **Components:** _no linked components_

### Rule 62

`deja ctx` produces a Markdown session summary with changed code excerpts, and `deja recall` returns a limited snippet page of about 4 KB.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.hi.md`: "`deja ctx <query>` | प्रॉम्प्ट में जोड़ने के लिए बदले हुए कोड अंशों वाला Markdown सार।"
  - `repository/docs/readme/README.hi.md`: "`deja recall <words>` | MCP `recall` मोड जैसा ही सीमित ~4 KB स्निपेट पेज (`DEJA_RECALL_GLOBAL=1` मौजूदा प्रोजेक्ट प्राथमिकता बंद करता है)।"
- **Components:**
  - `cmd/deja/guidance.go::recallTrustPolicy`, matched on named by the model while reading the business documents

### Rule 63

Users can save a session conclusion as a note with `deja promote`, export a redacted session summary with `deja share`, and sync between machines with watermark-based, idempotent, append-only export/import or SSH sync.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.hi.md`: "`deja promote <id>` | सेशन निष्कर्ष को नोट के रूप में सहेजता है (`--state accepted\|rejected\|superseded`, `--repo` `.deja/notes.jsonl` में लिखता है)।"
  - `repository/docs/readme/README.hi.md`: "`deja share <id>` | साझा करने के लिए रेडैक्ट किया गया सेशन सार निर्यात करता है।"
  - `repository/docs/readme/README.hi.md`: "`deja sync export\|import\|ssh` | मशीनों के बीच वॉटरमार्क-आधारित, idempotent और append-only सिंक।"
- **Components:** _no linked components_

### Rule 64

Selected local-history entries can be added to `.deja/memory.jsonl` to share checked project decisions and wrong turns with a team through Git.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.hi.md`: "जांचे हुए प्रोजेक्ट निर्णय और गलत रास्ते Git के जरिए टीम के साथ साझा करने के लिए अपने लोकल इतिहास से चयनित प्रविष्टियां `.deja/memory.jsonl` में जोड़ें:"
- **Components:** _no linked components_

### Rule 65

The MCP server registers one `deja` tool routed by `mode`; a separate context-search option provides a single `context_search` tool.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.hi.md`: "`deja mcp` केवल **एक ही टूल** `deja` पंजीकृत करता है जो `mode` द्वारा रूट होता है (प्रति टर्न 477 स्कीमा टोकन; पिछले छह टूल नाम `tools/call` पर समर्थित रहते हैं)। `deja mcp --context-search`, Qwen Code External Context MCP Profile v1 के लिए एकल `context_search` टूल देता है ([विवरण](../registry/qwen.md))।"
- **Components:**
  - `cmd/deja/mcp_instructions.go::mcpInstructions`, matched on named by the model while reading the business documents

### Rule 66

The `handoff` mode returns a structured packet for continuing on another agent.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.hi.md`: "`handoff` | सेशन ID या क्लाइंट नाम | `harness?` | दूसरे एजेंट पर जारी रखने के लिए संरचित पैकेट।"
- **Components:** _no linked components_

### Rule 67

If the embedding endpoint is unset or unreachable, lexical search and MCP recall continue to work normally.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ja.md`: "`DEJA_EMBED_URL` で `deja embed` をローカルの Ollama、LM Studio、または OpenAI 互換埋め込みエンドポイントへ向けると、BM25 上にハイブリッドベクトル再順位付けを追加できます。エンドポイント未設定・到達不能時も語彙検索と MCP 想起は通常通り動作します。"
- **Components:** _no linked components_

### Rule 68

Only masked text of up to approximately 2,000 characters is sent as vector data.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ja.md`: "ベクトルデータは `index.db` 隣の `.vectors.bin` に保存され、1,024 次元 float32 で 1,000 メッセージあたり約 4 MB です。マスク済み・最大 ~2k 文字のテキストのみが送信されます。"
- **Components:** _no linked components_

### Rule 69

The `OPENAI_API_KEY` is sent only to `https://api.openai.com`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ja.md`: "`DEJA_EMBED_URL` 未指定時は `DEJA_EMBED_OFF=1` または `DEJA_EMBED_URL=off` がない限り `localhost:11434` と `localhost:1234` を探索します。独自認証エンドポイントには `DEJA_EMBED_KEY` を使ってください（`OPENAI_API_KEY` は `https://api.openai.com` にのみ送信されます）。プレフィックス付きモデルには `DEJA_EMBED_QUERY_PREFIX` と `DEJA_EMBED_PASSAGE_PREFIX` を指定できます。"
- **Components:**
  - `internal/embed/client.go::embedAPIKey`, matched on name "OPENAI_API_KEY" in the code of internal/embed/client.go

### Rule 70

Indexing and search run locally and do not call external inference APIs. Network communication is limited to the documented update, SSH sync, version-check, configured embedding-endpoint, and release-check cases.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ja.md`: "インデックス構築と検索はすべてローカルで完結し、外部推論 API は呼び出しません。ネットワーク通信が発生するのは明示的な `deja update`／`deja sync ssh`、`deja doctor` のバージョン確認、設定された `deja embed` エンドポイント、および日次リリース確認（`DEJA_OFFLINE=1` または `DEJA_NO_UPDATE_NOTICE=1` で無効化可）のみです。"
- **Components:** _no linked components_

### Rule 71

When writing shared repository memory, secrets are masked and entries matching sensitive patterns are rejected.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ja.md`: "書き込み時に秘密情報マスクが行われ（機密パターンに一致した項目は拒否）、内容ハッシュ順にソートされた JSONL として `.deja/.gitattributes` の `merge=union` とともに保存されるため、並行ブランチの追記も綺麗にマージされます。クローン後のリポジトリでは非信頼境界として扱われます（`policy.json` の `{"activations":{"auto":{"repo":false}}}` でフック注入を無効化可能）。[リポジトリメモリガイド](https://vshulcz.github.io/deja-vu/guide/repo-memory.html)を参照してください。"
- **Components:** _no linked components_

### Rule 72

A cloned repository is treated as an untrusted boundary; hook injection can be disabled for repositories through the documented policy setting.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ja.md`: "書き込み時に秘密情報マスクが行われ（機密パターンに一致した項目は拒否）、内容ハッシュ順にソートされた JSONL として `.deja/.gitattributes` の `merge=union` とともに保存されるため、並行ブランチの追記も綺麗にマージされます。クローン後のリポジトリでは非信頼境界として扱われます（`policy.json` の `{"activations":{"auto":{"repo":false}}}` でフック注入を無効化可能）。[リポジトリメモリガイド](https://vshulcz.github.io/deja-vu/guide/repo-memory.html)を参照してください。"
- **Components:** _no linked components_

### Rule 73

The install.sh installer supports macOS and Linux, not Windows; Windows users must use another documented installation method.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ja.md`: "`install.sh` は macOS と Linux 向けのため Windows では `unsupported OS` で終了します。Windows では Scoop または winget を使うか、[最新リリース](https://github.com/vshulcz/deja-vu/releases/latest)の `deja-vu_<version>_windows_amd64.zip` を展開して `PATH` に配置してください："
- **Components:** _no linked components_

### Rule 74

For Trae IDE, deja does not read conversation logs from the encrypted database; its integration wires MCP and skills, with hooks available after IDE setup.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ja.md`: "全 55 のコーディングエージェントが同一のインデックス・CLI・MCP サーバーを共有します（`DEJA_*_ROOT` や各ツール独自の環境変数を尊重、[セッション形式レジストリ](https://vshulcz.github.io/deja-vu/registry/README.html)）。TRAE IDE のログは暗号化 DB にあるため、`deja install trae-ide` は会話ログを読み込まず MCP とスキル（IDE 設定後に `trae-ide-auto` でフック）を配線します。"
- **Components:**
  - `cmd/deja/install_trae_ide.go::traeIDESkill`, matched on name "ide" in traeIDESkill; name "trae" in traeIDESkill; name "skill" in traeIDESkill; +1 more
  - `cmd/deja/install_trae_ide.go::traeIDESkillPath`, matched on name "ide" in traeIDESkillPath; name "trae" in traeIDESkillPath; name "skill" in traeIDESkillPath; +1 more

### Rule 75

The MCP server exposes one multiplexed tool named deja, using a mode argument; the context-search profile instead exposes one context_search tool.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ja.md`: "`deja mcp` は **1 ツールのみ**（`deja`）を `mode` 引数で多重化して公開します（1 ターンあたり 477 schema tokens。旧 6 ツールの `tools/call` 呼び出しも後方互換で受け付けます）。`deja mcp --context-search` は Qwen Code External Context MCP Profile v1 向けに単一 `context_search` ツールを提供します（[詳細](../registry/qwen.md)）。"
- **Components:** _no linked components_

### Rule 76

Machine-to-machine history synchronization is watermark-based, idempotent, and append-only.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ja.md`: "`deja sync export\|import\|ssh` | ウォーターマーク付き・冪等・追記型のマシン間履歴同期。"
- **Components:** _no linked components_

### Rule 77

`policy.json` supports per-source activation settings for `local`, `imported`, and `repo`, with `search`, `mcp`, and `auto` options, plus `ignore` path globs, `auto_index`, and `search_only`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ko.md`: "`policy.json`(`DEJA_POLICY_FILE`): 출처별 활성화 규칙(`local` / `imported` / `repo`의 `search` / `mcp` / `auto`), `ignore` 경로 글롭, `auto_index`, `search_only`."
- **Components:**
  - `internal/index/manual.go::AllowBuild`, matched on name "auto_index" in the code of internal/index/manual.go
  - `internal/policy/policy.go::Policy`, matched on name "auto_index" in the code of internal/policy/policy.go
  - `internal/policy/policy.go::SearchOnlyOn`, matched on name "auto_index" in the code of internal/policy/policy.go

### Rule 78

The `exclude` setting accepts project names, path patterns, and `harness:<name>` entries.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ko.md`: "`exclude`: 줄별 제외할 프로젝트명, 경로 패턴 또는 `harness:<name>`(`DEJA_EXCLUDE_PROJECTS`, `DEJA_EXCLUDE_HARNESSES`)."
- **Components:**
  - `cmd/deja/sources.go::projectExcludePatterns`, matched on name "pattern" in projectExcludePatterns; name "exclude" in projectExcludePatterns; name "project" in projectExcludePatterns

### Rule 79

The `projects` setting maps checkout paths to project names so multiple worktrees can be grouped as one project.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ko.md`: "`projects`: `<path> = <name>` 매핑으로 여러 worktree를 하나의 프로젝트로 묶음."
- **Components:** _no linked components_

### Rule 80

`rules.md` contains persistent instructions that `deja rules sync` synchronizes to installed agent rule files.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ko.md`: "`rules.md`: `deja rules sync`로 설치된 에이전트 규칙 파일들에 동기화되는 상시 지침."
- **Components:** _no linked components_

### Rule 81

Hook output can be set to `safe` (the default: 2 KB / 3 sessions), `aggressive` (4 KB / 6 sessions), or `off`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ko.md`: "훅 출력량: `DEJA_RECALL=safe`(기본값, 2 KB / 3개 세션), `aggressive`(4 KB / 6개 세션), 또는 `off`."
- **Components:** _no linked components_

### Rule 82

Indexing and search run locally without remote inference; network communication is limited to the listed update, SSH sync, doctor version check, configured embedding endpoint, and daily release-version check actions.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ko.md`: "인덱싱과 검색은 원격 추론 없이 전적으로 로컬에서 실행됩니다."
  - `repository/docs/readme/README.ko.md`: "네트워크 통신은 사용자가 명시적으로 실행한 `deja update`, `deja sync ssh`, `deja doctor` 버전 확인, 직접 설정한 `deja embed` 엔드포인트, 그리고 일일 1회 릴리스 버전 확인(`DEJA_OFFLINE=1` 또는 `DEJA_NO_UPDATE_NOTICE=1`로 비활성화)에서만 발생합니다."
- **Components:** _no linked components_

### Rule 83

Known credential patterns are replaced with `[redacted:<kind>]` during indexing, leaving surrounding context searchable.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ko.md`: "알려진 자격 증명 형태(클라우드/공급자 키, Bearer 토큰, JWT, PEM/PGP 키 블록, 인증 정보 포함 URL, CLI 비밀번호 플래그, 고엔트로피 할당문)는 인덱싱 시 `[redacted:<kind>]`로 치환되어 주변 맥락만 검색 가능하게 남습니다."
- **Components:** _no linked components_

### Rule 84

When writing shared repository memory, secrets are masked automatically, and content is rejected if credential patterns remain.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ko.md`: "기록 시 자동으로 시크릿을 마스킹하며(자격 증명 패턴이 남아 있으면 거부), 콘텐츠 해시 순으로 정렬된 JSON Lines로 저장되고 `.deja/.gitattributes`의 `merge=union`과 결합해 병렬 브랜치 추가가 충돌 없이 병합됩니다."
- **Components:** _no linked components_

### Rule 85

Cloned repositories are treated as untrusted; hook injection can be disabled through the stated repository activation policy.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ko.md`: "복제된 저장소는 비신뢰 경계로 표시되어 로드됩니다(`policy.json`의 `{"activations":{"auto":{"repo":false}}}`로 훅 주입 비활성화 가능)."
- **Components:** _no linked components_

### Rule 86

When an embedding endpoint is unset or unreachable, lexical search and MCP recall continue to work.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ko.md`: "엔드포인트가 미설정이거나 연결되지 않아도 어휘 검색과 MCP 회상은 정상 작동합니다."
- **Components:** _no linked components_

### Rule 87

Embedding requests include only masked text, truncated to about 2,000 characters.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ko.md`: "마스킹 처리 후 ~2k 자 이내로 자른 텍스트만 임베딩 요청에 포함됩니다."
- **Components:** _no linked components_

### Rule 88

For a custom authenticated embedding endpoint, use DEJA_EMBED_KEY; OPENAI_API_KEY is sent only to https://api.openai.com.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.ko.md`: "사용자 지정 인증 엔드포인트는 `DEJA_EMBED_KEY`를 사용하세요(`OPENAI_API_KEY`는 `https://api.openai.com`으로만 전송됨)."
- **Components:**
  - `internal/embed/client.go::embedAPIKey`, matched on name "OPENAI_API_KEY" in the code of internal/embed/client.go

### Rule 89

Configure activation policies by origin (`local`, `imported`, or `repo`) and feature (`search`, `mcp`, or `auto`) in `policy.json`, with `ignore`, `auto_index`, and `search_only` globs.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.pt.md`: "`policy.json` (`DEJA_POLICY_FILE`): políticas de ativação por origem (`local`/`imported`/`repo` para `search`/`mcp`/`auto`), globs `ignore`, `auto_index`, `search_only`."
- **Components:**
  - `internal/index/manual.go::AllowBuild`, matched on name "auto_index" in the code of internal/index/manual.go
  - `internal/policy/policy.go::Policy`, matched on name "auto_index" in the code of internal/policy/policy.go
  - `internal/policy/policy.go::SearchOnlyOn`, matched on name "auto_index" in the code of internal/policy/policy.go

### Rule 90

Exclude projects, path patterns, or harnesses using `exclude` entries or the corresponding environment variables.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.pt.md`: "`exclude`: linhas com nomes de projeto, padrões de caminho ou `harness:<name>` (`DEJA_EXCLUDE_PROJECTS`, `DEJA_EXCLUDE_HARNESSES`)."
- **Components:**
  - `cmd/deja/sources.go::projectExcludePatterns`, matched on name "pattern" in projectExcludePatterns; name "exclude" in projectExcludePatterns; name "project" in projectExcludePatterns; +1 more

### Rule 91

Map multiple worktrees to one project in `~/.config/deja/projects`, then rebuild the index with `deja index --rebuild`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.pt.md`: "`projects`: mapeamentos `<path> = <name>` reunindo várias worktrees sob o mesmo projeto."
  - `repository/docs/readme/README.pt.md`: "Agrupe checkouts em `~/.config/deja/projects` (`~/work/repo = work`) e execute `deja index --rebuild`."
- **Components:** _no linked components_

### Rule 92

Maintain permanent rules in `rules.md` and synchronize them with instruction files using `deja rules sync`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.pt.md`: "`rules.md`: regras permanentes sincronizadas com arquivos de instrução via `deja rules sync`."
- **Components:** _no linked components_

### Rule 93

Set hook recall scope to `safe` (the default, up to 2 KB / 3 sessions), `aggressive` (up to 4 KB / 6 sessions), or `off`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.pt.md`: "Escopo de hooks: `DEJA_RECALL=safe` (padrão, teto 2 KB / 3 sessões), `aggressive` (4 KB / 6 sessões) ou `off`."
- **Not in the sources:** The quote gives the aggressive limits as 4 KB / 6 sessions but does not say they are ceilings.
- **Components:** _no linked components_

### Rule 94

A indexação e a busca devem ocorrer localmente, sem inferência remota.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.pt.md`: "Indexação e busca rodam totalmente locais, sem inferência remota."
- **Components:** _no linked components_

### Rule 95

Solicitações de rede só ocorrem quando o usuário executa explicitamente `deja update`, `deja sync ssh`, a checagem de versão do `deja doctor`, um endpoint configurado em `deja embed` ou a verificação diária de release; `DEJA_OFFLINE=1` ou `DEJA_NO_UPDATE_NOTICE=1` desativam as solicitações indicadas.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.pt.md`: "Solicitações de rede só acontecem quando você executa explicitamente `deja update`, `deja sync ssh`, a checagem de versão do `deja doctor`, um endpoint configurado em `deja embed` ou a verificação diária de release (`DEJA_OFFLINE=1` ou `DEJA_NO_UPDATE_NOTICE=1` desativam)."
- **Components:** _no linked components_

### Rule 96

Padrões conhecidos de credenciais são substituídos por marcadores de redação durante a indexação, mantendo o texto ao redor pesquisável.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.pt.md`: "Padrões conhecidos de credenciais (chaves de nuvem/provedores, tokens Bearer, JWTs, blocos PEM/PGP, credenciais em URLs, flags de senha em CLI, atribuições de alta entropia) são substituídos por `[redacted:<kind>]` na indexação, mantendo o texto ao redor pesquisável."
- **Components:** _no linked components_

### Rule 97

`deja forget` exclui sessões de reconstruções futuras; a configuração de exclusão pode filtrar projetos ou clientes inteiros.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.pt.md`: "`deja forget` exclui sessões de reconstruções futuras; `~/.config/deja/exclude` filtra projetos ou clientes inteiros (`harness:opencode`)."
- **Not in the sources:** A fonte menciona harnesses inteiros, não clientes inteiros.
- **Components:** _no linked components_

### Rule 98

A instalação da integração com MCP e hooks é opcional para o uso do binário isolado.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.pt.md`: "O binário isolado executa indexação, busca, `show`, `ctx` e `blame` integralmente sem integração com clientes; rodar `deja install` para configurar MCP e hooks é opcional (`optional`)."
- **Components:** _no linked components_

### Rule 99

Only redacted and truncated text (about 2,000 characters) is sent for embeddings.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.pt.md`: "Apenas texto redigido e truncado em ~2k caracteres é enviado."
- **Components:** _no linked components_

### Rule 100

If no embedding endpoint is configured or accessible, lexical search and MCP recall continue to function.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.pt.md`: "Sem endpoint configurado ou acessível, a busca lexical e o recall MCP continuam funcionando normalmente."
- **Components:** _no linked components_

### Rule 101

OPENAI_API_KEY is sent only to https://api.openai.com.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/readme/README.pt.md`: "Use `DEJA_EMBED_KEY` para endpoints próprios (`OPENAI_API_KEY` só é enviada para `https://api.openai.com`)."
- **Components:**
  - `internal/embed/client.go::embedAPIKey`, matched on name "OPENAI_API_KEY" in the code of internal/embed/client.go

### Rule 102

Network access is limited to commands the user runs for it and a daily release check; setting DEJA_OFFLINE=1 turns off the release check.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/npm/README.md`: "The network is used only by commands you run for it, such as `deja update` and `deja sync ssh`, and by a daily release check, which `DEJA_OFFLINE=1` turns off."
- **Components:** _no linked components_

### Rule 103

Repository memory entries are redacted on write, stored in sorted order with merge=union, and loaded for teammates who clone the repository; the trust policy can keep them out of hooks.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/npm/README.md`: "Entries are redacted on write, stored sorted with `merge=union` so parallel branches merge cleanly, and loaded for any teammate who clones the repository (`{"activations":{"auto":{"repo":false}}}` in the trust policy keeps them out of hooks)."
- **Components:** _no linked components_

### Rule 104

Indexing and search run locally and do not use remote inference.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "Indexing and search run locally with no remote inference."
- **Components:** _no linked components_

### Rule 105

Network requests are limited to the explicitly listed update, sync, version-check, configured embedding, and release-check cases; the daily release check can be disabled with the documented environment variables.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "Network requests occur only for explicit `deja update` / `deja sync ssh`, `deja doctor` version checks, configured `deja embed` endpoints, and a daily release version check (`DEJA_OFFLINE=1` or `DEJA_NO_UPDATE_NOTICE=1` disables it)."
- **Components:** _no linked components_

### Rule 106

Recognized credentials are replaced at index time with redaction markers, while surrounding text remains searchable.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "Known credential shapes (cloud/provider keys, bearer tokens, JWTs, PEM/PGP blocks, credential URLs, CLI password flags, high-entropy assignments) are replaced at index time with `[redacted:<kind>]` while leaving surrounding text searchable."
- **Components:** _no linked components_

### Rule 107

Sessions excluded with `deja forget` remain excluded across rebuilds.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "`deja forget` permanently excludes sessions across rebuilds, and `~/.config/deja/exclude` filters projects or whole harnesses (`harness:opencode`)."
- **Components:** _no linked components_

### Rule 108

`deja restore` recovers an uncommitted edit span without overwriting automatically.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "`deja restore <path>` | Recover an uncommitted `old_string` edit span replaced by an agent without overwriting automatically."
- **Components:** _no linked components_

### Rule 109

Users can configure activation rules for search, MCP, and auto behavior across local, imported, and repository origins, as well as path exclusions, auto-indexing, and search-only behavior.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "`policy.json` (`DEJA_POLICY_FILE`): origin activation rules (`activations` for `search`/`mcp`/`auto` across `local`/`imported`/`repo`), `ignore` path globs, `auto_index`, `search_only`."
- **Components:**
  - `internal/index/manual.go::AllowBuild`, matched on name "auto_index" in the code of internal/index/manual.go
  - `internal/policy/policy.go::Policy`, matched on name "auto_index" in the code of internal/policy/policy.go
  - `internal/policy/policy.go::SearchOnlyOn`, matched on name "auto_index" in the code of internal/policy/policy.go

### Rule 110

Users can exclude projects, path patterns, or named harness stores from processing.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "`exclude`: per-line project names, path patterns, or `harness:<name>` stores to skip (`DEJA_EXCLUDE_PROJECTS`, `DEJA_EXCLUDE_HARNESSES`)."
- **Components:**
  - `cmd/deja/sources.go::projectExcludePatterns`, matched on name "pattern" in projectExcludePatterns; name "exclude" in projectExcludePatterns; name "project" in projectExcludePatterns

### Rule 111

Users can map multiple worktree paths to one project name; grouped checkouts can then be reindexed with `deja index --rebuild`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "`projects`: `<path> = <name>` mappings unifying multiple worktrees under one project."
  - `repository/README.md`: "Group checkouts in `~/.config/deja/projects` (`~/work/repo = work`) and run `deja index --rebuild`."
- **Components:** _no linked components_

### Rule 112

Users can keep standing instructions synchronized across installed agent rules files with `deja rules sync`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "`rules.md`: standing instructions synced across installed agent rules files via `deja rules sync`."
- **Components:** _no linked components_

### Rule 113

Hook recall verbosity can be set to `safe` (the default, 2 KB / 3 sessions), `aggressive` (4 KB / 6 sessions), or `off`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "Hook verbosity: `DEJA_RECALL=safe` (default, 2 KB / 3 sessions), `aggressive` (4 KB / 6 sessions), or `off`."
- **Components:** _no linked components_

### Rule 114

Without a configured or reachable embeddings endpoint, lexical retrieval and MCP recall operate normally.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "Without a configured or reachable endpoint, lexical retrieval and MCP recall operate normally."
- **Components:** _no linked components_

### Rule 115

Embedding requests send redacted text only, truncated to approximately 2,000 characters.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "Redacted text only (truncated to ~2k chars) is sent during embedding."
- **Components:** _no linked components_

### Rule 116

For custom authenticated embedding endpoints, use DEJA_EMBED_KEY; OPENAI_API_KEY is sent only to https://api.openai.com.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "Use `DEJA_EMBED_KEY` for custom authenticated endpoints (`OPENAI_API_KEY` is only sent to `https://api.openai.com`)."
- **Components:**
  - `internal/embed/client.go::embedAPIKey`, matched on name "OPENAI_API_KEY" in the code of internal/embed/client.go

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
