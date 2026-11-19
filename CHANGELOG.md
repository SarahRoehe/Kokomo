# Changelog

Format: Version, Datum, Änderungen. Bei Änderungen an Dateistruktur oder Vorlagen steht ein **Migrationshinweis** für bestehende Projekte dabei.

## 0.1.0 – 2026-11-19

Erster Entwurf, noch nicht in einem Projekt getestet.

- Skill `process-modelling` (Schritt 3) als Prototyp mit Spezifikation, Heuristiken, Vorlagen
- Spezifikation der Schritte 1, 2 und 4 bis 8 (`docs/spec-workflow-overview.md`)
- Projektvorlage mit `knowledge/`-Gerüst und `workflow-feedback.md`
- Skript `scripts/new-project.ps1` (legt Projekt an, verlinkt Skills per Junction)
- Versionskontrolle: lokale Git-Repos je Workflow und Projekt, Commit-Vorschlag nach freigegebener Runde, `.claude/` im Projekt ignoriert
