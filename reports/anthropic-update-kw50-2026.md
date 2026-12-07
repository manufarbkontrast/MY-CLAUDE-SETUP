# 📡 Anthropic Update-Report – KW 50 (1. Dez – 7. Dez 2026)

---

## 🔴 Sofort relevant für dein Setup

### 📦 Claude Sonnet 4.5 endgültig retired (30. Nov)
Requests an `claude-sonnet-4-5` und `claude-sonnet-4-5-20250929` liefern jetzt Fehler. Anthropic empfiehlt Claude Sonnet 5.5.
→ **Aktion:** Prüfe ob Skills, Agents oder Rules noch `claude-sonnet-4-5` referenzieren. Ersetze durch `claude-sonnet-5-5`. Betrifft potenziell `rules/performance.md` (Model Selection) und Agent-Definitionen.

### 📦 Fast Mode für Opus 4.8 entfernt (30. Nov)
`speed: "fast"` mit `claude-opus-4-8` liefert Fehler. Wer Fast Mode braucht, muss zu Opus 5.5 migrieren.
→ **Aktion:** Prüfe `rules/performance.md` und Agent-Configs auf Opus 4.8 Fast-Mode-Referenzen.

### 🆕 `/plugin install <git-adresse>` direkt im Terminal (v2.1.337, 4. Dez)
Plugins können jetzt direkt via `git@`, `https://` oder `owner/repo` installiert werden — kein Umweg über Marketplace nötig.
→ **Aktion:** Vereinfacht die Plugin-Installation in `CLAUDE.md` erheblich. Der Abschnitt "Enabled Plugins" könnte um direkte Install-Befehle ergänzt werden.

### 🆕 Skills im Hintergrund ausführbar (v2.1.337, 4. Dez)
Skills können jetzt in Desktop-, Cloud- und Remote-Control-Sessions im Hintergrund laufen. `background: false` im Frontmatter erzwingt Konversations-Modus.
→ **Aktion:** Für lang laufende Skills (z.B. `security-review`, `codebase-audit-suite`) prüfen, ob Background-Modus sinnvoll ist. Evtl. Frontmatter in relevanten Skills ergänzen.

### 🆕 `claude mcp add --web` für Remote-MCP-Server (v2.1.335, 3. Dez)
Remote-MCP-Server können jetzt als claude.ai Connector hinzugefügt werden.
→ **Aktion:** Relevant für `gsc-mcp` und andere MCP-Server im Setup. Könnte die Einrichtung vereinfachen — Doku im SEO-Setup-Abschnitt aktualisieren.

### 🆕 Interrupt Hook Event (v2.1.335, 3. Dez)
Neuer Hook-Typ `Interrupt` verfügbar. Erlaubt Aktionen bei Unterbrechung einer Session.
→ **Aktion:** In `rules/hooks.md` dokumentieren. Potenzielle Nutzung: Auto-Save oder Statusmeldung bei Interrupt.

### 🔧 `claude -p` und SDK: Exit 1 bei ungeprüften Aktionen (v2.1.337, 4. Dez)
Runs im Auto-Modus enden jetzt mit `is_error: true` und Exit-Code 1, wenn eine Aktion nicht geprüft werden konnte. Opt-out via `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`.
→ **Aktion:** Falls du Skripte mit `claude -p` nutzt, prüfe ob sie Exit-Code 1 korrekt behandeln. Ggf. Env-Variable in `settings.json` setzen.

### 🔧 Auto-Compact jetzt ~400K auf 1M-Modellen (v2.1.334, 1. Dez)
Das Auto-Compact-Fenster wurde auf ca. 400K Token für aktuelle 1M-Modelle angehoben (Rollout).
→ **Aktion:** `rules/performance.md` (Context Management) aktualisieren — die bisherige Compact-Grenze ist nicht mehr korrekt.

### 🆕 Folder-Level REVIEW.md in `/code-review` (v2.1.334, 1. Dez)
Code-Reviews unterstützen jetzt ordnerspezifische REVIEW.md-Dateien.
→ **Aktion:** Für Module mit speziellen Review-Anforderungen REVIEW.md-Dateien anlegen. In `rules/coding-style.md` oder `/code-review`-Command dokumentieren.

### 🆕 MCP `built_in`-Feld in Hook-Events (v2.1.337, 4. Dez)
Hooks erhalten jetzt ein `built_in`-Feld in MCP-Server-Details, um eingebaute von benutzerdefinierten Servern zu unterscheiden.
→ **Aktion:** `PreToolUse`/`PostToolUse`-Hooks in `settings.json` können jetzt Built-in-MCP-Server filtern — nützlich für differenzierte Hook-Logik.

---

## 🟡 Interessant, kein sofortiger Handlungsbedarf

### 🆕 Terraform Provider für Claude Platform (beta, 3. Dez)
Infrastructure as Code für Anthropic-Ressourcen: Workspaces, Service Accounts, Managed Agents, Vaults. Quelle: `anthropics/anthropic` auf Terraform Registry.

### 🆕 Claude Managed Agents auf Amazon Bedrock (beta, 1. Dez)
AWS-betriebener Service mit IAM-Zugriffskontrolle. Auch in SDK v2.16.0 abgebildet.

### 🔧 SDK: `max_concurrent_calls` für Session Tool Runner (v2.16.0, 1. Dez)
Tool-Calls können jetzt parallel ausgeführt werden (default bleibt seriell). Relevant für Agent-Orchestrierung mit dem SDK.

### 🔧 SDK: Bash-Tool überarbeitet (v2.16.0, 1. Dez)
- Timeout auf 295s erhöht (vorher 120s)
- Output-Limit 30.000 Zeichen (vorher 100 KiB)
- Shell-Prozesse werden bei Timeout/Cancel korrekt beendet
- Tool-Timeout jetzt 325s (vorher 150s)

### 🔧 SDK: Middleware sieht jetzt Default-Headers inkl. Credentials (v2.17.0, 3. Dez)
**Breaking:** `APIRequest.headers` enthält jetzt `authorization`. Middleware, die Headers loggt, muss Credentials redaktieren.

### 🔧 SDK: `replace_all` mit Dateigrößen-Limit (v2.17.0, 3. Dez)
Ein `replace_all`-Edit, der die Dateigrößen-Grenze überschreitet (default 256 KiB), wird jetzt abgelehnt.

### 🔧 Tab-Completion für `/model`, `/effort`, `/mcp`, `/advisor`, `/tui`, `/color` (v2.1.335, 3. Dez)
Quality-of-Life-Verbesserung für die CLI.

### 🔧 Suche in `/help` (v2.1.336, 3. Dez) und `/model` bei >25 Modellen (v2.1.334, 1. Dez)
Verbesserte Navigation in der CLI.

### 🔧 Computer-Use-Approvals: 2h-Timeout (v2.1.335, 3. Dez)
Approvals laufen nach 2 Stunden ohne Nutzung ab (Clipboard/System-Shortcuts nach 30 Min), spätestens nach 24h.

### 🔧 Dataviz-Skill aktualisiert (v2.1.336, 3. Dez)
Der eingebaute Dataviz-Skill wurde aktualisiert. Dein Setup hat bereits den `dataviz`-Skill aktiv.

### 🔧 `/claude-api harness-audit` Command (v2.1.335, 3. Dez)
Neuer Diagnose-Command für API-Harness-Konfiguration.

### 🐛 Bugfixes diese Woche: 476 gesamt
- v2.1.334: 201 Fixes (u.a. Thinking-off auf Modellen die es nicht unterstützen, Self-hosted-Runner-Hangs)
- v2.1.335: 76 Fixes
- v2.1.336: 114 Fixes (u.a. Freeze bei großen Edits, `claude plugin update` HTTPS-Fallback)
- v2.1.337: 85 Fixes (u.a. Artifact-Publishing default private, Git-Status nach Compaction)

---

## ⚪ Zur Kenntnis

- **File Checks für Inference Hooks** (4. Dez) — Beta, nur Enterprise. Sicherheitsserver kann Datei-Uploads auf claude.ai prüfen.
- **Analytics API: Projects Usage** (30. Nov) — Beta, Enterprise. `GET /v1/organizations/analytics/projects` für neue Projekte.
- **Compliance API: Projects** (30. Nov) — Beta, Enterprise. `is_coordinated: true`, `chan_`-IDs, neuer `project_ids[]`-Filter.
- **SDK: Retired Sonnet 4.5 Modelle entfernt** (v2.15.0) — Typbereinigung im SDK.
- **SDK: Neue Error Codes** — `api_key_requester_unconfirmed`, `storage_not_ready`, `organization_url_fetch_disabled`, Cost-Report-Limits.
- **VSCode**: "Allow all edits" erlaubt jetzt auch Deletes; "Try again"-Button bei Sign-in-Fehlern.
- **Windows**: Bash-Command-Splitting-Fixes für Team/Enterprise/API-Keys; `disableWindowsBashCommandSplit`-Setting.

---

## 📊 Zusammenfassung

| Kategorie | Anzahl |
|-----------|--------|
| 🔴 Sofort relevant | 10 |
| 🟡 Interessant | 12 |
| ⚪ Zur Kenntnis | 7 |
| Bugfixes (Claude Code) | 476 |
| SDK-Versionen | 3 (v2.15.0 – v2.17.0) |
| Claude Code Versionen | 4 (v2.1.334 – v2.1.337) |

**⚠️ Grep-Ergebnis: Veraltete Modell-Referenzen im Repo**

Sonnet 4.5 (jetzt retired, gibt Fehler zurück!) gefunden in:
- `rules/performance.md:10` — "Sonnet 4.5 (Best coding model)" ← **KRITISCH**
- `agents/workers-performance-analyzer.md:5` — `model: claude-sonnet-4.5`
- `agents/workers-security-auditor.md:5` — `model: claude-sonnet-4.5`
- `agents/workers-test-generator.md:5` — `model: claude-sonnet-4.5`
- `commands/langchain-agent.md` — mehrfach `claude-sonnet-4-5`
- `commands/consult-claude.md:173` — `claude-sonnet-4-5`
- `skills/ai-sdk-core/` — 8+ Dateien mit `claude-sonnet-4-5-20250929`
- `agents/ai-engineer.md`, `agents/prompt-engineer.md` — Sonnet 4.5 Referenzen

**Hinweis:** Dieses Problem wurde bereits in KW25, KW27, KW28, KW33 und dem vorherigen KW49-Report gemeldet, aber noch nie behoben. Mit dem endgültigen Retirement (Fehler statt Fallback) ist die Korrektur jetzt dringend.

**Prioritäten für nächste Session:**
1. **DRINGEND:** `rules/performance.md` — Sonnet 4.5 → Sonnet 5.5 ersetzen
2. **DRINGEND:** 3 Worker-Agents mit `model: claude-sonnet-4.5` → `claude-sonnet-5-5` updaten
3. **HOCH:** `skills/ai-sdk-core/` — 8+ Dateien mit retired Model-ID updaten
4. **HOCH:** `commands/langchain-agent.md`, `commands/consult-claude.md` — Model-IDs aktualisieren
5. **MITTEL:** `rules/hooks.md` — Interrupt Hook Event dokumentieren
6. **MITTEL:** Auto-Compact-Grenze auf ~400K in Context-Management-Skills aktualisieren
7. **NIEDRIG:** Skills mit langer Laufzeit — `background: false` Frontmatter evaluieren

---

*Quellen: [Anthropic Release Notes](https://platform.claude.com/docs/en/release-notes/overview) · [Claude Code Changelog](https://code.claude.com/docs/en/changelog) · [anthropic-sdk-python CHANGELOG](https://github.com/anthropics/anthropic-sdk-python/blob/main/CHANGELOG.md) · [Claude Code Updates Tracker](https://releasebot.io/updates/anthropic/claude-code)*
