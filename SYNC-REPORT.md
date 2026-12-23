## Täglicher Sync-Report – 2026-12-23

### Git Status
- `git pull origin main`: Bereits aktuell, keine Konflikte

### Inventar

| Kategorie | Ordner | Dateien (.md) |
|-----------|--------|---------------|
| Skills    | 466    | 2715          |
| Agents    | –      | 182           |
| Commands  | 2      | 192           |
| Rules     | –      | 9             |

### Dateistatus
- settings.json: vorhanden
- registry.json: fehlt (wird lokal via `po --build` generiert)

### Leere / korrupte Dateien (1)
- `agents/deployment-engineer.md` — 0 Bytes (seit mehreren Tagen bekannt)

### Verzeichnisse ohne eigene .md (1)
- `skills/document-skills/` — Unterordner (docx, pdf, pptx, xlsx), keine eigene .md auf Ebene 1

### Lose Dateien in skills/ (1)
- `skills/cli-anything.md` — Einzelne .md ohne eigenes Verzeichnis

### Broken Symlinks in skills/ (7)
Alle zeigen auf `/Users/craftongmbh/paperclip/skills/...` — funktionieren nur auf dem lokalen Mac:
- `create-agent-adapter`
- `paperclip`
- `paperclip-create-agent`
- `para-memory-files`
- `pr-report`
- `release`
- `release-changelog`

### Sync-Status
- Skills: 466 Ordner, 2715 Markdown-Dateien — OK
- Agents: 182 Dateien (181 mit Inhalt, 1 leer) — 99.5%
- Commands: 192 Dateien — OK
- Rules: 9 Dateien — OK

### Hinweise
- Keine neuen Dateien seit gestern (22.12.)
- MCP-Server `lightpanda` und `dbhub` konnten in der Cloud-Umgebung nicht verbunden werden (erwartetes Verhalten — diese laufen nur lokal)
- Telegram-Benachrichtigung kann aus der Cloud-Umgebung nicht gesendet werden

### Gesamt
- **Skills gesamt**: 466
- **Agents gesamt**: 182 (1 leer)
- **Commands gesamt**: 192
- **Sync-Status**: 99.9%
