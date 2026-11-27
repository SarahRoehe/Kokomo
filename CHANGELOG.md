# Changelog

Format: Version, Datum, Änderungen. Bei Änderungen an Dateistruktur oder Vorlagen steht ein **Migrationshinweis** für bestehende Projekte dabei.

## 0.5.0 – 2026-11-27

- **Neuer Skill `feature-map`** (Schritte 6 und 7 zusammen, Entscheidung RE) mit 5 Runden: Backbone und Ziele, Features schneiden (Schnittregeln, Abdeckung), Strategie und Ausbaustufen (Strategie aus der Subdomänen-Art, Schnittachsen für Stufen, Größe S/M/L), Releases schneiden (Kriterien, MVP als Walking Skeleton, abhängigkeitsvollständig), Verankern.
- **Neue Artefakte:** `knowledge/roadmap/roadmap.md` (Ziele, Strategie je Subdomäne, Kriterien, Releases mit Ziel und Lernziel), `knowledge/roadmap/feature-map.md` (Backbone × Releases, Abhängigkeitsgraph als Mermaid, aus den Feature-Dateien erzeugt), `knowledge/features/F-<nr>-<kurzname>/F-<nr>-<kurzname>.md` (ein Ordner je Feature) und `_state/feature-map.yaml`. Neue ID-Formen `F-xxx.n` (Ausbaustufe), `REL-001` = MVP, `REL-999` = später. `GOAL`-IDs entstehen in `roadmap.md`, solange die Vision keine hat.
- **Entscheidungen:** Die Ausbaustufe ist die Einheit der Feature Story in Schritt 8. Schritt 8 wird ein eigener Skill `feature-story` (Detaillieren plus BDD je Stufe). BDD-Format ist Gherkin, die Ablage ist offen. Die geplanten Skills `feature-extraction`, `roadmap-planning` und `bdd-specs` entfallen.
- `roadmap/mvp.md` aus der Übersichtsspezifikation entfällt, das MVP ist ein Abschnitt in `roadmap/roadmap.md`.
- Der Skill enthält den Block "Sprachprüfung" wörtlich.
- **`context-mapping`:** Folgeschritt nennt `feature-map`.
- **Übersichtsspezifikation:** Schritte 6 und 7 verweisen auf die neue Spezifikation, Schritt 8 beschreibt die Story je Ausbaustufe, Gherkin und Sorgfalt nach Subdomänen-Art.

**Migrationshinweis:** Keine Migration nötig. Projekte, die Schritt 6 beginnen, erhalten die neuen Dateien durch den Skill. Die Skills kommen über die Junction automatisch an.

## 0.4.0 – 2026-11-26

- **Neuer Skill `context-mapping`** (Schritt 5) mit 4 Runden: Kontexte bestätigen (Kandidaten werden Bounded Contexts, Alternativen entschieden, Fremdsysteme als externe Kontexte), Subdomänen (Core/Supporting/Generic mit drei Prüffragen), Beziehungen und Muster (Upstream/Downstream nach Modelleinfluss, nicht nach Aufrufrichtung, Musterkatalog mit Signalen, teamabhängige Muster als Annahme), Verankern (Context Map, Abdeckung, Konsistenz).
- **Neue Artefakte:** `knowledge/context-map.md` (Mermaid-Diagramm aus der Beziehungstabelle `CM`, externe Kontexte, Teams), `domain/subdomains.md` (`SD`), `domain/bounded-contexts/BC-<nr>-<kurzname>.md` (eine Datei je Bounded Context, löst `bc-candidates.md` ab, ergänzt um Subdomäne, Sprache, Beziehungen) und `_state/context-mapping.yaml`. Neue ID-Präfixe `SD`, `CM`. Externe Kontexte bekommen IDs ab `BC-090`.
- **`interfaces.md`** bekommt in Schritt 5 die Spalte `Beziehung (CM)`. `bc-candidates.md` enthält danach nur noch Verweise auf die Kontextdateien. Die Übersicht aller Kontexte steht als Tabelle in `context-map.md`.
- Der Skill enthält den Block "Sprachprüfung" wörtlich (Feedback Nr. 7 aus dem Beispielprojekt, für diesen Skill erledigt).
- **Übersichtsspezifikation:** Schritt 5 verweist auf die neue Spezifikation.

**Migrationshinweis:** Keine Migration nötig. Projekte, die Schritt 5 beginnen, erhalten die neuen Dateien durch den Skill. Die Skills kommen über die Junction automatisch an.

## 0.3.0 – 2026-11-26

- **Neuer Skill `ubiquitous-language`** (Schritt 4) mit zwei Modi:
  - *Definieren:* Begriffsernte aus Schritt 3 und Vision, Runden Ernte, Konflikte (Synonyme, Homonyme, unscharfe Begriffe, Kunden- vs. Projektsprache), Definitionen, Verankern (Code-Namen, Sprachregeln, Rückschreiben in die Artefakte). Sammelvorschläge für risikoarme Punkte mit einer Bestätigungsfrage.
  - *Prüfen (Sprachwächter):* Prüfprotokoll `references/language-check.md`. Eindeutiges wird selbständig korrigiert und protokolliert (`K-<nr>`, umkehrbar mit `zurück K-<nr>`), Konflikte und Unsicherheiten führen zu Rückfragen. Geschützte Bereiche werden nie geändert.
- **Neues Artefakt** `knowledge/glossary.md` (ein Glossar mit Kontextfeld, Homonyme als getrennte Einträge) und `_state/ubiquitous-language.yaml`. Das Glossar ist ab Schritt 4 führend für Begriffe, `definitions.md` verweist auf `TERM` und behält nur Datenfelder.
- **`process-modelling`:** Sprachprüfung vor der Freigabefrage, falls ein Glossar existiert. Folgeschritt nennt den Skill `ubiquitous-language`.
- **Übersichtsspezifikation:** Schritt 4 verweist auf die neue Spezifikation. Statt `glossary.md` plus Glossar je BC gibt es ein Glossar. Sprachprüfung als gemeinsames Prinzip, Sprachwächter im Querschnitt.
- **Projektvorlage:** `CLAUDE.md` nennt das Glossar als verbindlich ab Schritt 4.

**Migrationshinweis:** Keine Migration nötig. Bestehende Projekte können in ihre `CLAUDE.md` die Zeile zum Glossar aus der Vorlage übernehmen. Die Skills kommen über die Junction automatisch an.

## 0.2.0 – 2026-11-20

Aus dem abgebrochenen ersten Testlauf (Feedback Nr. 1 und 2) und Beobachtungen zum Dialog.

- **Dialog:** Genau eine Frage pro Nachricht. Rückfragen zu Antworten einzeln und sofort, höchstens 2 je Thema, danach Annahme plus `Q`. Frageschlange intern in `_state/process-modelling.yaml`, Fortschrittszeile statt Fragenliste, Steuerkommandos (`ok`, `weiter`, `später`, `Kunde fragen`, `zurück`, `pause`, `Stand`). Ersetzt "5 bis 7 Fragen pro Durchgang".
- **Ausgangslage:** Das Big Picture ist die einzige ES-Quelle und eine grobe Skizze. Process Modelling spezifiziert Lücken, fehlende Definitionen und Regelwerke aus (Runde 1 mit Lückeninventur, Regelcheck in den Heuristiken).
- **Eingang:** Nur SVG-Export aus Miro (Feedback Nr. 1). PDF, CSV, Fotos entfallen. `workshop-notes.md` entfällt als erwarteter Eingang.
- **Werkzeug:** `skills/process-modelling/scripts/svg_to_es.py` (Feedback Nr. 2), erzeugt `big-picture.yaml`. IDs jetzt dreistellig (`EV-001`). Liegt im Skill statt in `workflow/scripts/`.
- **Artefakte:** `domain-knowledge.md` ersetzt durch `rules.md` (RULE) und `definitions.md` (DEF). Neue ID-Präfixe `RULE`, `DEF`.
- Reihenfolge der Events aus Pfeilen, Positionsnummern (`#010`) verworfen.

**Migrationshinweis:** Projekte aus 0.1.0: `tools/svg_to_es.py` im Projekt löschen (das Skript liegt jetzt im Skill), `domain-knowledge.md` gibt es nicht mehr, stattdessen `rules.md` und `definitions.md`. Vorlage und `new-project.ps1` sind unverändert.

## 0.1.0 – 2026-11-19

Erster Entwurf, noch nicht in einem Projekt getestet.

- Skill `process-modelling` (Schritt 3) als Prototyp mit Spezifikation, Heuristiken, Vorlagen
- Spezifikation der Schritte 1, 2 und 4 bis 8 (`docs/spec-workflow-overview.md`)
- Projektvorlage mit `knowledge/`-Gerüst und `workflow-feedback.md`
- Skript `scripts/new-project.ps1` (legt Projekt an, verlinkt Skills per Junction)
- Versionskontrolle: lokale Git-Repos je Workflow und Projekt, Commit-Vorschlag nach freigegebener Runde, `.claude/` im Projekt ignoriert
