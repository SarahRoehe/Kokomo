# Vorlagen für die Knowledge DB (Schritt 3)

Alle Dateien liegen unter `knowledge/`. Frontmatter bei jedem Artefakt, bei Sammeldateien pro Eintrag als Tabellenzeile oder Abschnitt mit eigener ID.

## Frontmatter-Konvention

```yaml
id: PROC-003
status: draft            # draft | reviewed | approved | blocked
source: [EV-014, Q-007]  # Board-Event, Frage, RE-Antwort
confidence: assumed      # confirmed | assumed
links: [BC-002, ACT-001]
```

## eventstorming/events.md

```markdown
# Events (Big Picture)

Quelle: Miro-Board vom <Datum>, übertragen durch RE.

| ID | Event | Akteur/System | Abschnitt | Pos | Status | Anmerkung |
|---|---|---|---|---|---|---|
| EV-001 | Bestellung aufgegeben | Kunde | Bestellung | 010 | draft | |

## Hotspots

| ID | Hotspot | Kontext | Bezug |
|---|---|---|---|
| HS-001 | Wer entscheidet im Streitfall? | Vertrieb sagt X, Lager sagt Y | EV-012 |
```

## eventstorming/workshop-notes.md

Freitext des RE direkt nach dem Workshop: Stimmung, Streitpunkte, wer was gesagt hat, Dinge die nicht aufs Board kamen.

## domain/process-model.md

```markdown
---
id: PROC-001
status: draft
source: [EV-001, EV-002, Runde 3]
confidence: assumed
links: [BC-001]
---
# PROC-001 Bestellung abwickeln

**Auslöser:** ACT-001 Kunde
**Ziel:** Bestellung ist bestätigt und bezahlt

| Schritt | Command | Event | Policy / Regel | Akteur |
|---|---|---|---|---|
| 1 | CMD-001 Bestellung aufgeben | EV-001 Bestellung aufgegeben | POL-001 Bei Bestellung Zahlung anfordern | ACT-001 |

**Ausnahmen:** EV-020 Zahlung fehlgeschlagen → POL-004 ...
**Offene Punkte:** Q-003
```

## domain/actors.md

| ID | Akteur | Typ (Rolle / System / extern) | Aufgaben | Quelle | Status |
|---|---|---|---|---|---|

## domain/read-models.md

| ID | Read Model | Nutzer | Entscheidung, die es stützt | Daten (Herkunft) | Status |
|---|---|---|---|---|---|

## domain/bc-candidates.md

```markdown
## BC-001 Bestellwesen (Kandidat)

- **Verantwortung:** ...
- **Enthaltene Prozesse/Events:** PROC-001, EV-001 ...
- **Begründung:** (Sprache, Änderungsgründe, Zuständigkeit)
- **Alternative:** Zusammen mit BC-002 als ein Kontext. Dagegen: ...
- **Status / Confidence:** draft / assumed
```

## domain/interfaces.md

| ID | Von BC | Nach BC / System | Gegenstand (Events/Daten) | Art (synchron/asynchron, bekannt?) | Status |
|---|---|---|---|---|---|

Das Beziehungsmuster der Context Map wird erst in Schritt 5 ergänzt.

## domain/domain-knowledge.md

| ID | Regel / Fakt | Gilt für (BC/Prozess) | Quelle | Confidence |
|---|---|---|---|---|

## open-questions.md

```markdown
| ID | Frage | Adressat (RE / Kunde) | Annahme | Betrifft | Status (offen / beantwortet) | Antwort |
|---|---|---|---|---|---|---|
| Q-001 | Gilt die Freigabegrenze auch für Bestandskunden? | Kunde | Ja, einheitlich 5.000 EUR | CMD-004, POL-002 | offen | |
```

## _state/process-modelling.yaml

```yaml
runde: 3
rundenstatus:
  1: approved
  2: approved
  3: in_arbeit
offene_fragen: [Q-004, Q-005]
fragen_an_kunde: [Q-001, Q-002]
entscheidungen:
  - datum: 2026-11-18
    runde: 2
    entscheidung: "Kunde = Rolle im Vertrieb, Buchhaltung bekommt eigenen Begriff"
    bezug: [ACT-001, TERM-003]
zwischenstand: |
  Freitext: aktuelle Zusammenfassung, ungespeicherte Änderungen
```
