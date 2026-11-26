# Workflow-Übersicht und Spezifikation der Schritte 1, 2 und 4 bis 8

Status: Entwurf (MVP). Schritt 3 steht in [Spezifikation Schritt 3](../skills/process-modelling/references/spec.md), Schritt 4 in [Spezifikation Schritt 4](../skills/ubiquitous-language/references/spec.md), Schritt 5 in [Spezifikation Schritt 5](../skills/context-mapping/references/spec.md).

## 0. Gemeinsame Prinzipien

- **RE = Sparringspartner und Freigeber.** Die KI schlägt vor, hinterfragt, strukturiert. Der RE gibt frei.
- **Knowledge DB = Markdown/YAML im Git-Repo.** Stabile IDs, Frontmatter mit `status`, `confidence`, `source`, `links`.
- **Status:** `draft → reviewed → approved`, zusätzlich `blocked` bei offener Kundenfrage.
- **Confidence:** `confirmed` (RE/Kunde bestätigt) oder `assumed` (KI-Vorschlag oder Annahme).
- **Kundenfragen** gehen nach `open-questions.md` (Adressat, Annahme, betroffene Artefakte). Die Arbeit läuft mit Annahme weiter.
- **Dialog statt Dump:** Skills stellen **genau eine Frage pro Nachricht** mit Default-Vorschlag. Rückfragen zu einer Antwort kommen ebenfalls einzeln und sofort (höchstens 2 je Thema, danach Annahme). Die Frageschlange liegt intern in `_state/`, nicht im Chat.
- **Zustand in Dateien**, nicht im Chat (`_state/<skill>.yaml`), damit Pause und Fortsetzen funktionieren.
- **Sprache:** Mix. Fachbegriffe der Domäne in der Sprache des Kunden (Deutsch), Strukturbegriffe englisch (Event, Command, Policy, Aggregate, Bounded Context, Feature, Given/When/Then).
- **Traceability:** Vision-Ziel → Feature → Command/Event → Szenario ist über IDs verlinkt.
- **Querschnitt:** Der Domain-Critic und der Consistency-Checker (siehe Abschnitt 9) können nach jedem Schritt aufgerufen werden.
- **Sprachprüfung:** Ab Schritt 4 prüft jeder Skill seinen Entwurf vor der Freigabefrage gegen das Glossar (Sprachwächter, Skill `ubiquitous-language`, Modus B). Neue Skills übernehmen dafür den Abschnitt "Sprachprüfung" wörtlich.

ID-Präfixe: `VIS` Visionselement, `GOAL` Ziel, `PER` Persona, `EV`, `CMD`, `POL`, `RM`, `ACT`, `PROC`, `BC`, `IF`, `TERM` Glossarbegriff, `SD` Subdomain, `CM` Context-Map-Beziehung, `F` Feature, `REL` Release/MVP-Schnitt, `SC` Szenario, `Q` offene Frage, `HS` Hotspot.

## 1. Product Vision Workshop → Product Vision

**Typ:** Workshop (Mensch), KI nur in Vor- und Nachbereitung.

**Ziel:** Gemeinsames Verständnis von Zielen, Nutzern, Nutzen und Abgrenzung.

**Input:** Kundenbriefing, vorhandene Dokumente.
**Output:** `vision/vision.md` mit:
- Vision Statement (Zielgruppe, Bedürfnis, Produkt, Nutzen, Differenzierung)
- Ziele (`GOAL-xxx`) mit Erfolgsmaß, soweit bekannt
- Zielgruppen und Personas (`PER-xxx`), grob
- Scope-Grenzen (was ist ausdrücklich nicht Teil)
- Annahmen und Risiken

**KI-Rolle (MVP):**
- Vorbereitung: Fragenkatalog und Workshop-Ablauf aus dem Briefing erzeugen.
- Nachbereitung: RE-Notizen in die Vision-Struktur bringen, Lücken als Fragen markieren.
- Optional: Der bestehende Skill `impact-map` kann Ziele, Akteure und Wirkungen strukturieren.

**Gate:** RE gibt frei, Kunde bestätigt die Vision schriftlich (außerhalb des Workflows).

## 2. ES Workshop (Big Picture) → ES-Modell

**Typ:** Workshop (Mensch), vor Ort mit Klebezetteln, danach Übertragung nach Miro durch den RE.

**Output:** SVG-Export des Big-Picture-Frames aus Miro in `eventstorming/`. Das Big Picture ist die einzige ES-Quelle und eine grobe Skizze mit Lücken, fehlenden Definitionen und Regelwerken. Workshop-Notizen sind optional.

**Ingest:** Nur **SVG** (enthält Sticky-Farbe = Typ, Positionen und Pfeile = Reihenfolge). PDF, CSV und Fotos sind nicht Teil des Workflows. Der Skill aus Schritt 3 wandelt das SVG mit `scripts/svg_to_es.py` in `big-picture.yaml` und prüft die Plausibilität im Dialog.

**Später:** KI-Unterstützung im Workshop (Live-Rückfragen, Lückenerkennung).

## 3. Analyse, Anreicherung, Verfeinerung

Siehe [Spezifikation Schritt 3](../skills/process-modelling/references/spec.md). Prototyp: Skill `process-modelling`.

## 4. Definition of Ubiquitous Language → Glossar

Siehe [Spezifikation Schritt 4](../skills/ubiquitous-language/references/spec.md). Skill: `ubiquitous-language` mit zwei Modi.

- **Modus A Definieren (Schritt 4):** Begriffsernte aus Schritt 3 und Vision, Konflikte (Synonyme, Homonyme, unscharfe Begriffe), Definitionen, Code-Namen, Rückschreiben in die Artefakte. Output: `knowledge/glossary.md` (ein Glossar, Kontext je Begriff, Homonyme als getrennte Einträge). Ab dann ist das Glossar führend für Begriffe, `definitions.md` behält nur Datenfelder.
- **Modus B Sprachwächter (ab Schritt 4, querschnittlich):** Jeder Skill prüft seinen Entwurf vor der Freigabefrage gegen das Glossar (`references/language-check.md`). Eindeutiges (verbotene Synonyme, Schreibvarianten, Umbenennungen) wird selbständig korrigiert und protokolliert, Konflikte und Unsicherheiten führen zu Rückfragen.

**Gate:** Jeder Fachbegriff in Events/Commands/Read Models hat einen Glossareintrag oder eine bewusste Ausnahme. Konflikte sind entschieden oder als `Q` erfasst.

**Rückkopplung:** Neue Konflikte können BC-Grenzen aus Schritt 3 ändern. Betroffene Artefakte gehen auf `draft`.

## 5. Context Mapping → Context Map

Siehe [Spezifikation Schritt 5](../skills/context-mapping/references/spec.md). Skill: `context-mapping` mit 4 Runden.

- **Runde 1 Kontexte bestätigen:** BC-Kandidaten werden Bounded Contexts, offene Alternativen werden entschieden, Fremdsysteme werden externe Kontexte.
- **Runde 2 Subdomänen:** Einordnung Core / Supporting / Generic mit Begründung (Differenzierung, Komplexität, als Standard erhältlich), Zuordnung zu den Kontexten.
- **Runde 3 Beziehungen und Muster:** je Kontextpaar Upstream/Downstream (wessen Modell gilt, nicht wer aufruft) und Muster (Partnership, Shared Kernel, Customer/Supplier, Conformist, Anti-Corruption Layer, Open Host Service, Published Language, Separate Ways). Muster, die von unbekannten Teambeziehungen abhängen, bleiben Annahme.
- **Runde 4 Verankern:** `context-map.md` (Mermaid-Diagramm plus Beziehungstabelle `CM`), `domain/subdomains.md` (`SD`), eine Datei je Bounded Context in `domain/bounded-contexts/` (löst `bc-candidates.md` ab), Spalte "Beziehung (CM)" in `interfaces.md`.

**Gate:** Jeder BC ist einer Subdomäne zugeordnet. Jede Schnittstelle hat eine Beziehung mit Muster. Core-Subdomänen sind benannt (Input für die Roadmap). Diagramm und Tabelle stimmen überein, Sprachprüfung ohne offene Befunde.

**Rückkopplung:** Grenzänderungen in Runde 1 setzen betroffene Artefakte aus Schritt 3 auf `draft`. Glossarkontexte werden über die Sprachprüfung angepasst.

## 6. Extract Features → Feature Description (high level)

**Ziel:** Feature-Schnitt, der für KI-Agenten im SWE umsetzbar ist: **ein Feature = ein zusammenhängender Nutzerwert in einem Bounded Context, eigenständig abnehmbar.**

**Input:** Prozessmodell, Read Models, Context Map, Personas, Ziele.

**Output:** `features/F-xxx.md` (Status `draft`), high level:
- Titel, Kurzbeschreibung, Nutzer/Persona, Nutzen und Rückbezug auf `GOAL`
- BC, beteiligte Commands/Events/Read Models (IDs)
- Abhängigkeiten zu anderen Features und BCs
- Grobe UX-Hinweise (Screens, Interaktionen)
- Vorläufige Größen- und Risikoeinschätzung
- Out of Scope, Annahmen

**Dialog:**
1. KI schlägt Features pro Prozess und BC vor. Jedes Feature wird gegen den Schnittregeln geprüft (siehe unten).
2. RE schneidet um: zusammenlegen, teilen, verwerfen.
3. KI zeigt **Abdeckung**: Welche Events/Commands sind keinem Feature zugeordnet? Welche Ziele haben kein Feature?

**Schnittregeln (Startpunkt):**
- Ein Feature liegt in genau **einem** BC. Abläufe über mehrere BCs werden zu mehreren Features mit definierten Schnittstellen.
- Es liefert einen für Persona oder System erkennbaren Nutzen.
- Es ist unabhängig abnehmbar, auch wenn andere Features fehlen (ggf. mit Stub für Nachbarn).
- Es ist durch einen KI-Agenten in einem zusammenhängenden Arbeitsgang umsetzbar. Warnsignal: mehr als ca. 3 bis 5 Commands oder mehrere Aggregates mit unabhängigen Invarianten.
- Zu groß: aufteilen entlang Commands, Rollen oder Varianten (Happy Path vs. Ausnahmen). Zu klein: Features zusammenlegen, die dieselbe Abnahme teilen.

**Gate:** Alle relevanten Commands sind einem Feature zugeordnet oder bewusst ausgeschlossen. Jedes Feature hat BC, Nutzer, Nutzen und Abhängigkeiten.

## 7. Roadmap / Prio / Planning → MVP-Plan und Feature Map

**Ziel:** MVP-Schnitt und Reihenfolge der Features.

**Input:** Features, Subdomain-Einordnung, Vision-Ziele, Abhängigkeiten.

**Output:**
- `roadmap/mvp.md`: Kriterien, MVP-Features, Begründung, bewusste Auslassungen, Lernziele und Risiken
- `roadmap/feature-map.md`: Features nach Release (`REL-xxx`), Abhängigkeitsgraph (Mermaid), Reihenfolge
- Priorität und Release im Feature-Frontmatter

**Dialog:**
1. RE nennt Kriterien (Wert, Risiko, Aufwand, Lernziel, Abhängigkeit). Die KI schlägt Gewichtung vor.
2. KI schlägt MVP-Schnitt vor. Prüfregeln: Core-Subdomains zuerst, Abhängigkeiten vollständig im Schnitt, mindestens ein durchgängiger Nutzerfluss (Walking Skeleton).
3. KI zeigt, was ohne ein Feature im MVP bricht (Abhängigkeitsanalyse).
4. RE entscheidet. Die Annahmen zur Priorisierung werden festgehalten.

**Hinweis:** Der bestehende Skill `story-map` kann die Reihenfolge als Story Map nach Release-Scheiben darstellen. Für den MVP optional.

**Gate:** MVP ist definiert, Abhängigkeiten sind aufgelöst, jedes Feature hat Release und Priorität. Der RE hat freigegeben und bei Bedarf mit dem Kunden abgestimmt.

## 8. BDD → ACs → Feature Description (low level)

**Ziel:** Selbsttragende Feature Story mit BDD-Specs, die ein KI-Agent im SWE ohne Rückfragen umsetzen kann.

**Input:** Feature (high level), Prozessmodell, Glossar, Context Map, Read Models.

**Output:** `features/F-xxx.md` erweitert um:
1. **Ziel und Wert** (Rückbezug auf Vision)
2. **BC und Sprache:** relevante Glossarbegriffe (IDs)
3. **Domänenmodell-Ausschnitt:** Commands, Events, Policies, Aggregates, Read Models mit Regeln und Invarianten
4. **BDD-Szenarien** (`SC-xxx`), Format wird beim Test festgelegt (Gherkin oder Markdown)
5. **Schnittstellen** zu anderen BCs laut Context Map
6. **UX-Hinweise**
7. **Out of Scope, offene Annahmen**
8. **Definition of Done**

**Szenarienableitung (Systematik):**
- Pro Command: Happy Path, Verletzung je Invariante, Berechtigung, Pflichtfelder
- Pro Policy: Auslöser, Ergebnis, Fehlerfall
- Pro Read Model: Inhalt, leerer Zustand, Berechtigung
- Pro Schnittstelle: Erfolg, Fehler, Nichtverfügbarkeit
- Szenarien nutzen nur Glossarbegriffe. Keine Implementierungsdetails.

**Dialog:** KI erzeugt Szenarien-Vorschlag, markiert Annahmen. RE reviewt, die KI prüft Abdeckung gegen Commands, Policies und Invarianten.

**Gate (Feature Story ready):**
- Jede Invariante und jeder Command hat mindestens ein Szenario.
- Alle Begriffe stammen aus dem Glossar (Sprachprüfung ohne offene Befunde).
- Keine offenen `Q` mit Status `blocked` für dieses Feature (oder ausdrücklich als Annahme akzeptiert).
- Der RE hat `approved` gesetzt.

## 9. Querschnittliche Agenten

- **Domain-Critic:** Adversarialer Reviewer. Sucht Widersprüche, Lücken, Sprachkonflikte, versteckte Annahmen, zu große BCs. Gibt Findings mit Verweis auf Artefakt-IDs.
- **Sprachwächter:** Teil des Skills `ubiquitous-language` (Modus B), bereits umgesetzt. Prüft Begriffe gegen das Glossar, korrigiert Eindeutiges, fragt bei Konflikten.
- **Consistency-Checker:** Prüft Links, IDs, Status und Abdeckung (Event → Feature, Command → Szenario). Die Sprache prüft der Sprachwächter. Meldet Artefakte, die von `draft`/`blocked` Vorgängern abhängen.
- **Workshop-Facilitator:** Erzeugt Fragenlisten für den Kunden aus `open-questions.md` und Workshop-Ablaufpläne für Schritt 1 und für Folgetermine.

Im MVP werden diese als Prompt-Vorlagen in den Skills geführt und später zu eigenen Agenten ausgebaut.

## 10. Umsetzungsplan für Skills (MVP)

| Priorität | Skill | Schritt | Status |
|---|---|---|---|
| 1 | `process-modelling` | 3 | Prototyp vorhanden |
| 2 | `ubiquitous-language` | 4 + Sprachwächter | Prototyp vorhanden |
| 3 | `context-mapping` | 5 | Prototyp vorhanden |
| 4 | `feature-extraction` | 6 | offen |
| 5 | `bdd-specs` | 8 | offen |
| 6 | `roadmap-planning` | 7 | offen |
| 7 | `vision-synthesis` | 1 | offen |
| 8 | Domain-Critic, Consistency-Checker | Querschnitt | offen |

Reihenfolge: Wir bauen die Skills in der Reihenfolge, in der wir sie mit dem Beispielprojekt durchlaufen. Schritt 3 ist zuerst fertig, damit der Test beginnen kann.

## 11. Offene Punkte (beim Test klären)

- Genauigkeit des SVG-Skripts gegen weitere Boards (Wortumbruch, Bereichszuordnung)
- BDD-Format (Gherkin oder Markdown) und Konsumenten
- Feature-Größenregeln: Passen die Warnsignale in der Praxis?
- Braucht Runde 5 (BC-Grenzen) einen Folge-Workshop mit dem Kunden?
- Wie viel UX gehört in die Feature Story (Skizzen, Wireframes, nur Text)?
- Wie viel Template-Struktur vertragen die Dateien, bevor sie dem RE zu schwer werden?
