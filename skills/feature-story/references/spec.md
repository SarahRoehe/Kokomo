# Spezifikation: Feature Story mit BDD-Specs (Spezifikationsabschnitt)

## Zweck und Einordnung

Der Workflow besteht aus der **Discovery-Phase** (Schritte 1 bis 7, bis zur freigegebenen Feature Map und Roadmap) und dem **Spezifikationsabschnitt** (dieser Skill, früher "Schritt 8"). Beide sind getrennte Abschnitte mit eigenem Skill, eigener Session und einer festen Schnittstelle. Die Nummer 8 bleibt als Bezeichnung in der Übersichtsspezifikation erhalten, der Skill hängt aber nicht von `feature-map` ab außer über die Schnittstelle unten.

Ziel: je Ausbaustufe eine **selbsttragende Feature Story mit BDD-Specs**, die ein KI-Agent im SWE ohne Rückfragen umsetzen kann. Statt kleinteiliger User Stories entsteht eine Story je Stufe, weil KI-Agenten ganze Stufen in einem Arbeitsgang umsetzen können.

**Nicht Teil des Skills:** Fragen von Architekt und Entwicklern im SWE-Prozess, Rückkopplung aus dem SWE, technische Architektur, Aufwände, Sprints. Die Knowledge DB ist so strukturiert, dass man das später anschließen kann (stabile IDs, Szenario-IDs).

## Schnittstelle zur Discovery-Phase (Eingang)

Eingang ist die freigegebene Feature Map. Konkret:

- `roadmap/feature-map.md` (Backbone × Releases, Reihenfolge) und `roadmap/roadmap.md` (Ziele, Strategie, Releases)
- `features/F-<nr>-<kurzname>/F-<nr>-<kurzname>.md` mit der Stufentabelle (Nutzen, Umfang, bewusst Ausgelassenes, Abhängigkeiten, Release, Reihenfolge, Größe, Risiko, Status)
- die Modellartefakte der Schritte 3 bis 5 und das Glossar

**Die Ausbaustufe bleibt die Einheit.** Der Skill ändert an der Feature-Datei nur den Story-Status und den Verweis auf die Story. Was er über Umfang oder Schnitt lernt, geht als Befund an `feature-map`.

## Entscheidungen

**Entscheidung (RE, 2026-11-27): Die Ausbaustufe ist die Einheit der Feature Story.** Die Größenregel gilt für die Stufe.

**Entscheidung (RE, 2026-11-27): BDD-Format Gherkin.**

**Entscheidung (RE, 2026-11-29): Ablage als Markdown mit Gherkin-Blöcken.** Eine Datei je Stufe (`F-004.1-grundplan.md`) im Ordner des Features, Szenarien als ` ```gherkin `-Blöcke. Begründung: Die Story soll selbsttragend sein, also Ziel, Modell, Szenarien, Schnittstellen und DoD in einer Datei. Das passt zur Knowledge DB (Frontmatter, IDs, Diff-lesbar) und vermeidet Verweise zwischen zwei Dateien je Stufe. Ein Export in `.feature`-Dateien ist später aus den Blöcken maschinell möglich, falls ein Werkzeug (Cucumber o. ä.) das verlangt. Konsument der Specs ist zunächst der KI-Agent im SWE, der Markdown lesen kann.

**Entscheidung (Vorschlag der KI, vom RE zu bestätigen): Szenario-IDs `SC-<Stufe>-<lfd>`**, z. B. `SC-004.1-03`. Die Stufen-ID im Namen macht die Zugehörigkeit sichtbar, die laufende Nummer ist stabil und wird nie wiederverwendet.

**Entscheidung (Vorschlag der KI, vom RE zu bestätigen): Je Session eine Stufe** (Feedback Nr. 15, Nr. 6). Der Zustand muss die Wiederaufnahme allein tragen (siehe Übergabe in `templates.md`). Nach jeder freigegebenen Stufe empfiehlt der Skill einen Commit und eine neue Session mit fertigem Einstiegssatz.

## Aufbau der Story

Die Abschnitte der Story und ihre Quellen:

| Abschnitt | Inhalt | Quelle |
|---|---|---|
| Ziel und Wert | Nutzer, Nutzen, Ziel (`GOAL`), Rückbezug auf Vision | Feature-Datei, Roadmap |
| Bounded Context und Sprache | BC, Subdomäne, Art, relevante Glossarbegriffe (`TERM`) mit Code-Name | BC-Datei, Glossar |
| Domänenmodell-Ausschnitt | Commands, Events, Policies, Aggregates, Read Models, Felder, Regeln und Invarianten mit IDs | Prozessmodell, Regeln, Definitionen, Read Models |
| Szenarien | Gherkin je Command, Policy, Read Model, Schnittstelle, mit `SC`-ID und Verweis auf die Regel | Ableitung nach `heuristics.md` |
| Schnittstellen | zu anderen BCs laut Context Map (Richtung, Beziehung, Fehlerverhalten) | `interfaces.md`, `context-map.md` |
| UX-Hinweise | Verhalten und Inhalte, keine Layouts | Feature-Datei, RE |
| Out of Scope und Annahmen | bewusst Ausgelassenes der Stufe, Annahmen mit `Q` | Feature-Datei, Dialog |
| Definition of Done | prüfbare Punkte für den Agenten | Vorlage plus Stufe |
| Abdeckung | Matrix Command, Policy, Invariante, Read Model, Schnittstelle gegen `SC` | erzeugt aus den Szenarien |

Die Abdeckungsmatrix wird aus den Szenarien erzeugt und nicht von Hand gepflegt. Bei Abweichung gelten die Szenarien.

## Dialog und Runden

4 Runden je Stufe (siehe `SKILL.md`): Eingang und Umfang, Detaillieren, Szenarien, Gate und Freigabe. Es gelten die Dialogregeln aus den Vorgänger-Skills (eine Frage pro Nachricht, Default-Vorschlag, höchstens 2 Rückfragen je Thema), mit zwei Anpassungen:

- **Szenarien als Sammelvorschlag je Einheit** (Command, Policy, Read Model, Schnittstelle) mit einer Bestätigungsfrage.
- **Lücken einzeln mit Ausgangslage, Folge und höchstens drei Optionen** (Feedback Nr. 13).

## Gate, Rückkopplung, Zustand

**Gate:** siehe `SKILL.md`, Abschnitt "Abschluss einer Stufe".

**Rückkopplung:**

- Umfang oder Schnitt der Stufe passt nicht: Befund für `feature-map`. Die Stufe bleibt `draft`, bis der RE entschieden hat.
- Neue Fachbegriffe: über die Sprachprüfung ins Glossar.
- Grenzprobleme zwischen Kontexten: Befund für `context-mapping`.
- Bei Neuplanung durch `feature-map` nennt dieser Skill (bzw. `feature-map`) die betroffenen Stories. Ihr Status geht nach Freigabe der Neuplanung auf `draft`.

**Zustand:** `_state/feature-story.yaml` mit je Stufe Status und Runde, Frageschlange, Entscheidungen, Sprachprüfungen und einer **Übergabenotiz** (`uebergabe`), die die Wiederaufnahme in einer neuen Session allein trägt.

## Noch offen (beim Test klären)

1. Trägt die Systematik der Szenarienableitung (Core, Supporting, Generic) oder entstehen zu viele oder zu wenige Szenarien je Stufe?
2. Ist die Story für den KI-Agenten im SWE wirklich selbsttragend? (Prüfen mit einem echten Umsetzungsversuch, später.)
3. Umfang der UX-Inhalte in der Story.
4. Reicht die Übergabenotiz in `_state/` für den Sessionwechsel? Wachsen Story-Dateien so, dass das Wiederlesen teuer wird?
5. Braucht es einen maschinellen Export nach `.feature`-Dateien?
6. Szenarien der Übergangslösungen: genügt ein eigenes Szenario oder braucht es einen Ablöse-Hinweis in der späteren Stufe?
