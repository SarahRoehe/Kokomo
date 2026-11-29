# Heuristiken (Feature Story mit BDD-Specs)

## Lückeninventur (Start, Runde 1)

Suche still je Stufe nach Lücken und führe sie in der Frageschlange. Jede Lücke wird dem RE einzeln mit **Ausgangslage, Folge für die Story und höchstens drei Optionen** vorgelegt. Vorher gegen bestätigte Entscheidungen aus Schritt 3 bis 7 prüfen: Bestätigtes nur als Hinweis nennen.

| Lücke | Signal | Beispielfrage |
|---|---|---|
| Command ohne Regel | Command der Stufe hat keine `RULE` und keine Invariante | "CMD-010 hat keine Regel für den Zeitraum. Gibt es ein Maximum? Vorschlag: keine Grenze, Annahme (Q)." |
| Feld ohne Definition | Feld im Umfang fehlt in `definitions.md` oder hat keinen Wertebereich | "Für 'Saattiefe' fehlt die Einheit. Vorschlag: Zentimeter." |
| Berechtigung offen | Command oder Read Model ohne Akteur oder Rolle | "Wer darf CMD-011 auslösen? Vorschlag: nur ACT-001." |
| Schnittstelle ohne Fehlerverhalten | `IF` ohne Verhalten bei Fehler oder Nichtverfügbarkeit | "Was passiert, wenn IF-003 nicht antwortet? Vorschlag: a) Vorgang abbrechen, b) merken und später senden." |
| Begriff ohne Glossareintrag | neuer Fachbegriff in Feature oder Regeln | Befund für die Sprachprüfung |
| Offene `Q` zur Stufe | `Q` mit Status offen oder blocked | "Q-030 ist noch offen und betrifft F-004.1. Mit Annahme weiterarbeiten oder warten?" |
| Umfang unklar oder zu groß | mehr Szenarien als etwa 25, oder mehrere unabhängige Nutzenversprechen | Befund für `feature-map`: "F-004.1 trägt zwei Nutzen. Teilen in Neuplanung?" |
| Nachbarstufe ohne Story | Abhängigkeit hat noch keine freigegebene Story | Hinweis, ob die Stufe zuerst dran ist oder die Abhängigkeit als bekannt gilt |

## Domänenmodell-Ausschnitt (Runde 2)

- Nimm nur die Elemente, die der **Umfang der Stufe** nennt, plus die Elemente, auf die sie direkt angewiesen sind (z. B. ein Read Model, das ein Command liest). Nichts aus späteren Stufen.
- Das **Datenmodell der Stufe** (Felder, Wertebereiche) wird aus der Feature-Datei übernommen und nicht neu verhandelt.
- Jede Invariante bekommt eine ID: die `RULE-xxx` aus `rules.md`, sonst eine neue `INV-xxx` im Story-Frontmatter mit Verweis, damit `rules.md` später nachgezogen werden kann.
- Formuliere Invarianten als prüfbare Aussage ("Eine Lieferung hat höchstens ein Datum"), nicht als Verfahren.

## Szenarienableitung (Runde 3)

| Einheit | Szenarien (Mindestmenge) |
|---|---|
| **Command** | Happy Path. Je Invariante eine Verletzung (Ergebnis: Ablehnung mit fachlichem Grund, keine Zustandsänderung). Berechtigung (nicht berechtigter Akteur). Pflichtfelder und Wertebereiche (ein Szenario je Gruppe, mit `Scenario Outline` bei vielen Werten). |
| **Policy** | Auslöser tritt ein, erwartetes Ergebnis. Auslöser tritt nicht ein, nichts geschieht. Fehlerfall im Ergebnis (z. B. Zielkontext nicht erreichbar). |
| **Read Model** | Inhalt mit Daten. Leerer Zustand. Berechtigung (wer sieht was). Sortierung oder Filter, falls im Umfang. |
| **Schnittstelle** | Erfolg. Fachlicher Fehler der Gegenseite. Nichtverfügbarkeit. Bei Anti-Corruption Layer oder Conformist: Übersetzung bzw. Übernahme eines Begriffs. |
| **Übergangslösung (Ü)** | Ein Szenario, das das Übergangsverhalten beschreibt (z. B. Import statt Maske), mit Hinweis auf die spätere Ablösung. |

## Sorgfalt nach Subdomänen-Art

| Art | Umfang der Szenarien |
|---|---|
| Core | alle Invarianten (Verletzung und Einhaltung), alle Varianten und Ausnahmen der Stufe, Randwerte, Berechtigungen, Fehlerverhalten der Schnittstellen |
| Supporting | Happy Path, wichtige Regeln (die mit Wirkung nach außen), Berechtigung, ein Fehlerfall je Command |
| Generic | Integrationsszenarien: Anmeldung gelingt, Anmeldung scheitert, Dienst nicht erreichbar. Keine Szenarien für die Fachlogik der Standardlösung. |

Richtwert: Eine Stufe hat etwa 8 bis 25 Szenarien. Deutlich mehr ist ein Warnsignal für eine zu große Stufe (Befund für `feature-map`), deutlich weniger bei Core ein Hinweis auf übersehene Invarianten.

## Gherkin-Stil

- **Ein Szenario prüft eine Regel oder einen Fluss.** Der Titel nennt das Ergebnis, nicht den Ablauf ("Lieferung am Feiertag wird abgelehnt").
- `Given` beschreibt den fachlichen Zustand, `When` genau eine Handlung (Command oder Auslöser), `Then` das von außen Beobachtbare (Event, Read Model, Ablehnung mit Grund). Keine Implementierungsdetails (kein "in der Datenbank", kein Endpunkt).
- Nur **Glossarbegriffe** und Akteure aus `actors.md`. Namen von Commands und Events wie im Prozessmodell.
- Konkrete, fachlich sprechende Beispieldaten. `Scenario Outline` mit `Examples` für Wertebereiche. `Background` nur, wenn alle Szenarien der Datei dieselbe Voraussetzung haben.
- Jedes Szenario hat eine **ID** (`SC-004.1-03`) als Tag oder Kommentar in der ersten Zeile und einen Verweis auf Regel, Command oder Policy (`@RULE-011`). Annahmen sind mit `@assumed` und dem `Q` gekennzeichnet.
- Szenarien sind **voneinander unabhängig** und in beliebiger Reihenfolge ausführbar.
- Sprache: Schlüsselwörter englisch, Text deutsch.

Beispiel:

```gherkin
@SC-004.1-03 @CMD-010 @RULE-011
Scenario: Plan mit einem Auftrag ohne Lieferadresse wird abgelehnt
  Given der Disponent hat einen offenen Auftrag ohne Lieferadresse
  When er den Lieferplan für die Woche erzeugt
  Then wird kein Lieferplan erzeugt
  And er erhält den Hinweis, dass bei dem Auftrag die Lieferadresse fehlt
```

## Selbsttragend-Prüfung (Runde 4)

Frage dich für die Story, als wärst du ein Agent, der nur Story, Glossar und verlinkte Artefakte kennt:

1. Ist klar, **wer** was **wozu** tut (Nutzer, Nutzen, Ziel)?
2. Sind alle **Begriffe** über das Glossar oder die Story erklärt, auch Code-Namen?
3. Sind **Felder, Einheiten und Wertebereiche** angegeben, wo ein Szenario sie braucht?
4. Ist jede **Regel** formuliert und durch Szenarien belegt?
5. Ist klar, was **nicht** zur Stufe gehört (Out of Scope), und auf welchen Stufen sie aufbaut?
6. Sind **Schnittstellen** mit Richtung, Gegenstelle und Fehlerverhalten beschrieben?
7. Gibt es **Annahmen**, die der Agent kennen muss, mit `Q`-Verweis?
8. Ist die **Definition of Done** prüfbar (Szenarien laufen, nichts aus Out of Scope gebaut)?

Jede Antwort "nein" ist ein Befund, der dem RE einzeln gemeldet wird, nicht stillschweigend ergänzt.

## Umgang mit Neuplanung und Änderungen

- Ändert `feature-map` Umfang, Release oder Schnitt einer Stufe mit Story, nennt der Skill die betroffenen `SC` und setzt die Story nach der Freigabe der Neuplanung auf `draft`.
- Wird ein Szenario geändert oder entfernt, behält die ID ihre Nummer. Entfernte Szenarien stehen mit Status `entfallen` in der Abdeckung, damit Verweise nicht ins Leere laufen.
