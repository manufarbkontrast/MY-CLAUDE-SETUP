# 📡 Anthropic Update-Report – KW 49 (25. Nov – 1. Dez 2026)

> Automatisch generiert am 1. Dezember 2026 — Große Claude Code Releases, Sonnet 4.5 Retirement, Mod-API-Explosion

## 🔴 Sofort relevant für dein Setup

### 1. 🆕 Skills von MCP-Servern (Beta) (Claude Code v2.1.332, 25. Nov.)

MCP-Server können jetzt eigene Skills exponieren, sichtbar als `server:skill` im `/`-Menü. Das ist direkt relevant für deine MCP-Server (dbhub, gsc-mcp, lightpanda, linkedin).

**Typ:** 🆕 Neues Feature
**Relevanz:** Prüfe, ob deine installierten MCP-Server Skills mitbringen. Falls ja, könnten einige deiner 466 manuellen Skills durch native Server-Skills ersetzt oder ergänzt werden. Besonders `gsc-mcp` und `dbhub` könnten vorgefertigte Skills für häufige Abfragen liefern.

### 2. 🆕 `PreSkillShellCommand` Hook-Event (Claude Code v2.1.332, 25. Nov.)

Neuer Hook-Typ: Kann Shell-Befehle ablehnen, die beim Laden eines Skills oder Commands inline ausgeführt werden.

**Typ:** 🆕 Neues Feature
**Relevanz:** Direkt relevant für `settings.json` → `PreToolUse`-Hooks. Ergänze einen `PreSkillShellCommand`-Hook, um zu kontrollieren, welche Skills Shell-Befehle beim Laden ausführen dürfen. Erhöht die Sicherheit bei den 466 Skills und externen Plugin-Skills.

### 3. 🆕 REVIEW.md-Support für `/code-review` (Claude Code v2.1.333, 30. Nov.)

Lokale Code-Reviews folgen jetzt einer `REVIEW.md`-Datei im Repository-Root des Default-Branch.

**Typ:** 🆕 Neues Feature
**Relevanz:** Erstelle eine `REVIEW.md` im Root von `my-claude-setup` (und anderen Repos), um Review-Regeln projektspezifisch zu definieren. Dein Setup nutzt `/code-review` intensiv — damit werden Reviews konsistenter.

### 4. ⚠️ Plugin-Marketplaces: Auto-Update ab 30. Nov. Default (Claude Code v2.1.333)

Plugin-Marketplaces in managed `extraKnownMarketplaces` werden ab sofort standardmäßig automatisch aktualisiert. Deine 6 Marketplaces (claude-hud, awesome-claude-code-toolkit, levnikolaevich-skills, claude-night-market, skills-curated, agricidaniel-claude-seo) sind betroffen.

**Typ:** 🔧 Behavior Change
**Relevanz:** Falls du Auto-Updates für bestimmte Marketplaces nicht willst, setze `"autoUpdate": false` explizit in `settings.json` → `extraKnownMarketplaces` für jeden betroffenen Eintrag. Ohne Aktion werden alle automatisch aktualisiert.

### 5. 📦 Claude Sonnet 4.5 retired (API, 30. Nov.)

`claude-sonnet-4-5-20250929` und `claude-sonnet-4-5` geben jetzt Fehler zurück. Empfohlen: Migration zu Claude Sonnet 5.5.

**Typ:** 📦 Model Retirement
**Relevanz:** **`rules/performance.md` ist veraltet** — referenziert noch "Sonnet 4.5" als "Best coding model" und "Haiku 4.5" / "Opus 4.5". Diese Modellnamen müssen auf die aktuellen Versionen aktualisiert werden (Sonnet 5.5, Haiku 5.5, Opus 5.5). Zusätzlich referenzieren ~80 Dateien in `skills/` und `agents/` diese alten Modell-IDs — ein Grep+Replace ist fällig.

### 6. 🔧 Fast Mode für Opus 4.8 entfernt (API, 30. Nov.)

Requests mit `speed: "fast"` an `claude-opus-4-8` geben jetzt Fehler. Für Fast Mode: Migration zu Opus 5.5.

**Typ:** 🔧 Behavior Change
**Relevanz:** Prüfe, ob Skills oder Agents `speed: "fast"` mit Opus 4.8 kombinieren. Falls ja, auf Opus 5.5 umstellen oder `speed` entfernen.

### 7. 🆕 Workflow-Agent einzeln stoppbar (Claude Code v2.1.333, 30. Nov.)

Claude kann jetzt einen einzelnen laufenden Agent eines Workflows stoppen, während die anderen weiterlaufen.

**Typ:** 🆕 Neues Feature
**Relevanz:** Relevant für `rules/agents.md` und die Agent-Orchestrierung (`/orchestrate`). Verbessert die Kontrolle bei Multi-Agent-Workflows — ein hängender Agent blockiert nicht mehr alles.

---

## 🟡 Interessant, kein sofortiger Handlungsbedarf

### 8. 🆕 Massive Mod/Plugin-API-Erweiterungen (Claude Code v2.1.333, 30. Nov.)

v2.1.333 bringt eine Explosion an neuen Mod-APIs:
- `$.http.stream`, `$.http.fetch` mit Base64-Bodies und 10-Min-Timeout
- `$.fs.remove`, `$.fs.rename`, `$.fs.copy` mit Compare-and-Set
- `$.model.stream` und `$.model.complete` mit Schema/Thinking
- `$.session.load` für Resume/Clear/Branch/Rewind
- `$.session.waitUntil` für graceful Exit in `-p` und SDK
- `$.state.set` mit `lasts: "transcript"` (überlebt Kompaktierung)
- OpenTelemetry-Support für Mods (`claude_code.plugin_event`)
- `CommandRow`, `Placeholder`, `Ask` Render-Sites
- `$.ui.render`, `$.ui.toast` mit Placement/Priority
- Traits für registrierte Tools (read-only, destructive, etc.)

**Typ:** 🆕 Neues Feature
**Relevanz:** Falls du eigene Mods/Plugins entwickelst (z.B. claude-hud Integration), sind diese APIs ein Gamechanger. Besonders `$.model.stream` und `$.session.load` ermöglichen komplexere Plugin-Logik.

### 9. 🆕 Easel: Built-in Chart-Mod (Claude Code v2.1.330, 20. Nov.)

Neuer eingebauter Mod, der automatisch Charts zeichnet — bei Anfragen und unter MCP-Metrik-Ergebnissen. Abschaltbar via `/config`.

**Typ:** 🆕 Neues Feature
**Relevanz:** Nützlich für GSC-MCP-Daten (Clicks/Impressions-Visualisierung) und SEO-Audits. Kein Setup-Aufwand nötig.

### 10. 🔧 Scheduled Tasks / `/loop` jetzt bis 30 Tage (Claude Code v2.1.330, 20. Nov.)

Recurring Tasks laufen jetzt bis zu 30 Tage statt 7, solange die Session aktiv bleibt.

**Typ:** 🔧 Verbesserung
**Relevanz:** Langläufige Monitoring-Tasks (z.B. SEO-Crawl-Überwachung) profitieren direkt.

### 11. 🆕 `optionalDependencies` in Plugin-Manifests (Claude Code v2.1.331, 23. Nov.)

Plugins können jetzt optionale Abhängigkeiten deklarieren. Diese Dependency-Plugins können einzeln deaktiviert werden.

**Typ:** 🆕 Neues Feature
**Relevanz:** Verbessert Plugin-Management bei deinen 20+ Plugins. Kein sofortiger Handlungsbedarf.

### 12. 🐛 PushNotification-Fix für Scheduled Tasks (Claude Code v2.1.331, 23. Nov.)

PushNotification sagte Headless-Runs (wie dieser Scheduled Task) fälschlich, das Terminal sei aktiv, statt den tatsächlichen Push-Status zu melden.

**Typ:** 🐛 Bugfix
**Relevanz:** Direkt relevant für diesen wöchentlichen Update-Scout — Notifications sollten jetzt zuverlässiger ankommen.

### 13. 🔧 SDK v2.15.0: Sonnet 4.5 Models entfernt (Python SDK, 30. Nov.)

Retired Models aus SDK-Typen entfernt. Neue Error-Codes für Admin-API und Cost-Report-Limits. Credential-Refresh-Fixes.

**Typ:** 🔧 Verbesserung
**Relevanz:** Falls du die Python-SDK nutzt, `pip install --upgrade anthropic` ausführen. Die alten Model-IDs generieren jetzt Client-seitige Fehler.

---

## ⚪ Zur Kenntnis

- **Enterprise Analytics API** meldet jetzt die neue Projects-Experience (Beta) — nur für Enterprise-Orgs relevant
- **Compliance API** deckt die neue Projects-Experience ab (Beta) — Enterprise-only
- **Code Mode** jetzt auf Bedrock, GCP Agent Platform, Microsoft Foundry und Claude Platform on AWS (v2.1.331)
- **`oidc.groups_jsonpath`** für Claude-Apps-Gateway (v2.1.331) — JSONPath für Gruppen aus Objekt-Listen
- **API-Connectivity-Check** in `claude doctor` (v2.1.331)
- **VSCode: `/fork`** zum Forken einer Konversation (v2.1.330)
- **VSCode: `/workflows`** öffnet Agent-Map mit laufenden Workflows (v2.1.330)
- **VSCode: `claudeCode.escapeStopsClaude`** Setting (v2.1.330)
- **100+ Bugfixes** in v2.1.330–v2.1.333, u.a.: WebFetch-Freezes, Kompaktierungs-Hänger, Hook-Loops (`asyncRewake` max 8), Memory-Leaks bei vielen Dateiänderungen, MCP-Tool-Call-Hänger

---

## 📋 Empfohlene Aktionen (Priorität)

1. **`rules/performance.md` aktualisieren** — Modellnamen von Sonnet/Haiku/Opus 4.5 auf 5.5 ändern
2. **`REVIEW.md` erstellen** — Review-Regeln für `/code-review` definieren
3. **`settings.json`**: `PreSkillShellCommand`-Hook hinzufügen
4. **`settings.json`**: `autoUpdate`-Verhalten der `extraKnownMarketplaces` prüfen
5. **Skills/Agents Audit** — ~80 Dateien mit veralteten Model-IDs (Sonnet 4.5) identifizieren und updaten

---

*Quellen: [Anthropic Release Notes](https://platform.claude.com/docs/en/release-notes/overview) · [API Release Notes](https://platform.claude.com/docs/en/release-notes/api) · [Claude Code Releases](https://github.com/anthropics/claude-code/releases) · [Python SDK Releases](https://github.com/anthropics/anthropic-sdk-python/releases)*
