# Spezifikation Schritt 3: Process Modelling per Rückfragedialog

Status: Entwurf (MVP-Stufe 1)
Beteiligte: Requirements Engineer (RE, Sparringspartner und Freigeber) + KI-Skill `process-modelling`

## 1. Ziel

Aus dem Big-Picture-Event-Storming (vom RE nach Miro übertragen) entsteht im Dialog zwischen RE und KI ein **Prozessmodell**: Prozesse, Commands, Policies, Read Models, Akteure, Bounded-Context-Kandidaten, Schnittstellen, Daten und Domänenwissen.

Die KI ist **Interviewer**, nicht Generator. Sie stellt gezielte Rückfragen, schlägt Annahmen vor und strukturiert. Der RE entscheidet.

## 2. Scope MVP

In Scope:
- Eingang: Eventliste aus dem Big Picture in beliebiger Form (Miro-CSV, Text, Screenshot) plus optional `workshop-notes.md`
- Dialogische Runden 1 bis 5
- Persistenz des Stands als Markdown/YAML in der Knowledge DB
- Pause/Fortsetzen, Status je Artefakt, offene Kundenfragen

Nicht in Scope (spätere Iterationen):
- Normiertes Ingest-Schema und automatische Prüfung des Miro-Exports
- KI-Unterstützung im Workshop selbst
- Rückkopplung aus dem SWE-Prozess
- Schritte 4 bis 8 (Glossar, Context Map, Features, Roadmap, BDD) werden separat spezifiziert

## 3. Knowledge-DB-Struktur (Ausschnitt für Schritt 3)

```
knowledge/
  vision/                      (aus Schritt 1, Eingang)
  eventstorming/
    events.md                  Rohmaterial aus dem Big Picture
    workshop-notes.md          Nachbereitungsnotiz des RE
  domain/
    process-model.md           Prozesse mit Ablauf, Commands, Policies
    actors.md
    read-models.md
    bc-candidates.md           BC-Kandidaten mit Begründung
    interfaces.md              Schnittstellen zwischen BCs und zu Fremdsystemen
    domain-knowledge.md        Regeln, Daten, Begriffe mit Quelle
  open-questions.md            Offene Punkte mit Adressat (RE / Kunde)
  _state/
    process-modelling.yaml     Dialogzustand: Runde, Fortschritt, Entscheidungen
```

### Frontmatter-Konvention (alle Artefakte)

```yaml
id: PROC-003            # stabile ID, Präfix je Typ
status: draft           # draft | reviewed | approved | blocked
source: [EV-014, Q-007] # Quelle: Board-Event, Frage, RE-Antwort
confidence: assumed     # confirmed | assumed
links: [BC-002, ACT-001]
```

ID-Präfixe: `EV` Event, `CMD` Command, `POL` Policy, `RM` Read Model, `ACT` Akteur, `PROC` Prozess, `BC` Bounded-Context-Kandidat, `IF` Interface, `Q` offene Frage, `HS` Hotspot.

Regel: Alles, was nicht vom RE bestätigt ist, bleibt `confidence: assumed`. Alles, was auf eine Kundenantwort wartet, hat `status: blocked` und einen Eintrag in `open-questions.md`.

## 4. Dialogablauf

### Start

1. KI liest `eventstorming/` und `_state/process-modelling.yaml` (falls vorhanden).
2. Neuer Start: KI fasst das Board in max. 10 Zeilen zusammen und lässt den RE korrigieren. Fortsetzung: KI nennt Runde, Stand und offene Punkte.
3. Der RE wählt Runde oder bestätigt den Vorschlag.

### Regeln für alle Runden

- Maximal **5 bis 7 Fragen pro Durchgang**, nach Wirkung sortiert (Frage mit dem größten Einfluss auf Modell und BC-Grenzen zuerst).
- Jede Frage nennt **Anlass** (welches Event/Artefakt), **Vorschlag der KI** als Default und **Antwortoptionen**, soweit sinnvoll. Der RE kann mit "ok" den Vorschlag übernehmen.
- Antwort "weiß ich nicht / Kunde fragen" erzeugt einen `Q`-Eintrag mit Adressat Kunde, Annahme und betroffenen Artefakten. Die Arbeit läuft mit der Annahme weiter.
- Am Rundenende: Zusammenfassung des Stands, Diff zu den Artefakten, Freigabe durch den RE (`reviewed` oder `approved`).
- Die KI schreibt nur nach Rundenabschluss oder auf ausdrückliche Bitte in die Knowledge DB. Zwischenstand liegt in `_state/`.
- Die KI erfindet keine Fachlichkeit. Vorschläge sind als Vorschlag gekennzeichnet.

### Runden

| Runde | Fokus | Output | Typische Prüfung durch die KI |
|---|---|---|---|
| 1 Verstehen | Überblick, Lücken, Reihenfolge | Bereinigte Eventliste, Prozessabschnitte, Hotspots | Fehlende Zwischenschritte, doppelte/ähnliche Events, Events nicht in Vergangenheitsform, ungeklärte Reihenfolge |
| 2 Akteure und Auslöser | Wer löst aus, was reagiert | `actors.md`, Zuordnung Event ↔ Akteur/System | Events ohne Auslöser, manuell vs. automatisch, externe Systeme |
| 3 Commands und Policies | Ursache und Folge | Commands und Policies je Prozess | Reaktionen auf Fehler-/Ausnahmeevents, implizite Regeln ("immer wenn ...") |
| 4 Read Models und Daten | Informationsbedarf bei Entscheidungen | `read-models.md`, Daten je Command | Entscheidungen ohne Datengrundlage, Daten ohne Herkunft |
| 5 Cluster und Grenzen | Aggregates, BC-Kandidaten, Interfaces | `bc-candidates.md`, `interfaces.md` | Begriffe mit mehreren Bedeutungen, Änderungsgründe, Teamzuständigkeiten, Kopplung |

Runden dürfen wiederholt werden. Spätere Runden können Änderungen an früheren auslösen. Die KI weist dann auf die betroffenen Artefakte hin und setzt sie auf `draft`.

## 5. Fragenkatalog und Heuristiken

Die KI nutzt diese Heuristiken, um Fragen zu bilden:

- **Lücke:** Zwischen zwei Events liegt ein fachlicher Sprung.
- **Auslöser fehlt:** Event ohne Akteur, Command oder Policy.
- **Ausnahme:** Zu einem Erfolgsevent fehlt das Fehlerevent.
- **Entscheidung:** Ein Command setzt voraus, dass jemand etwas weiß oder prüft.
- **Sprachkonflikt:** Gleicher Begriff in verschiedenen Prozessabschnitten oder bei verschiedenen Akteuren.
- **Verschiedene Änderungsgründe:** Zwei Bereiche ändern sich aus unterschiedlichen Gründen oder durch verschiedene Stakeholder.
- **Daten ohne Besitzer:** Information wird gelesen, aber nirgends erzeugt.

Diese Liste ist ein Startpunkt und wird beim Test mit dem Beispielprojekt ergänzt.

## 6. Pause, Fortsetzen, Blockaden

- Der Dialogzustand liegt in `_state/process-modelling.yaml` (aktuelle Runde, beantwortete und offene Fragen, getroffene Entscheidungen mit Zeitstempel).
- Der Skill kann jederzeit unterbrochen werden. Beim Wiederaufruf liest er den Zustand und meldet: "Du warst in Runde 3, 4 Fragen offen, 2 Punkte warten auf den Kunden".
- Eine Runde gilt als **abgeschlossen**, wenn der RE sie freigibt. Offene Kundenfragen blockieren die Runde nicht, wenn eine Annahme vorliegt. Betroffene Artefakte behalten `confidence: assumed`.
- Auf Wunsch erzeugt der Skill aus `open-questions.md` eine **Fragenliste für den Kunden** (kurz, verständlich, ohne DDD-Jargon, mit Kontext je Frage).

## 7. Definition of Done für Schritt 3

- Alle Events aus dem Big Picture sind einem Prozess, einem Akteur oder System und einer Reihenfolge zugeordnet.
- Zu jedem Prozess existieren Commands und Policies, soweit fachlich relevant.
- Entscheidungsrelevante Read Models sind benannt.
- BC-Kandidaten haben eine Begründung und mindestens eine genannte Alternative.
- Schnittstellen zwischen BCs sind benannt (Art und Richtung noch ohne Context-Map-Muster, das folgt in Schritt 5).
- Alle offenen Kundenfragen sind in `open-questions.md` mit Annahme erfasst.
- Der RE hat die Artefakte freigegeben (`reviewed` oder `approved`).

## 8. Offene Punkte (beim Test mit dem Beispielprojekt klären)

1. Export-Format aus Miro (CSV, draw.io-XML oder PDF) und ob die Sticky-Farbe mitgeliefert wird
2. Sticky-Schema (Farbe/Tag = Typ, Positionsnummer `#010`) praktikabel?
3. Sprache der Artefakte (Deutsch, Englisch oder gemischt)
4. BDD-Format (Gherkin oder Markdown) und Konsumenten, relevant erst für Schritt 8
5. Granularität der Fragen: Sind 5 bis 7 pro Durchgang passend?
6. Braucht Runde 5 einen separaten Folge-Workshop oder reicht der Dialog?
