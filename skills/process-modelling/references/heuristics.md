# Heuristiken für Rückfragen (Schritt 3)

Nutze diese Heuristiken, um aus dem aktuellen Stand Fragen zu bilden. Wähle pro Durchgang die mit der größten Wirkung auf Modell und BC-Grenzen. Formuliere kurz, nenne den Anlass (ID) und einen Default-Vorschlag.

## Runde 1: Verstehen

| Heuristik | Signal | Beispielfrage |
|---|---|---|
| Lücke | Fachlicher Sprung zwischen zwei Events | "Zwischen *Bestellung aufgegeben* (EV-003) und *Ware versendet* (EV-004) fehlt etwas. Vorschlag: *Zahlung geprüft* und *Ware kommissioniert*. Passt das?" |
| Duplikat | Ähnliche Namen | "EV-007 *Auftrag angelegt* und EV-012 *Bestellung erfasst*: dasselbe oder verschieden?" |
| Zeitform | Event nicht in Vergangenheit | "EV-009 *Rechnung erstellen* ist ein Command. Welches Event meinst du, *Rechnung erstellt*?" |
| Reihenfolge | Parallel oder sequenziell unklar | "Passieren EV-005 und EV-006 nacheinander oder unabhängig?" |
| Hotspot | Offene Frage auf dem Board | "HS-002: Wer entscheidet bei Streitfall? Wurde das im Workshop geklärt?" |

## Runde 2: Akteure und Auslöser

| Heuristik | Signal | Beispielfrage |
|---|---|---|
| Auslöser fehlt | Event ohne Akteur/Command/Policy | "Wer oder was löst EV-011 aus?" |
| Manuell/automatisch | Unklar, ob Mensch oder System | "Passiert *Rechnung versendet* automatisch oder manuell?" |
| Externes System | Hinweis auf Fremdsystem | "Kommt *Bonitätsprüfung* aus einem externen System? Welches, und wie wird es angebunden?" |
| Rolle | Mehrere Rollen für ähnliche Aufgaben | "Dürfen Sachbearbeiter und Teamleiter beide freigeben?" |

## Runde 3: Commands und Policies

| Heuristik | Signal | Beispielfrage |
|---|---|---|
| Ausnahme | Erfolgsevent ohne Fehlerevent | "Was passiert, wenn *Zahlung* fehlschlägt? Gibt es ein Event dafür?" |
| Implizite Regel | "immer wenn", "dann automatisch" | "Du sagst 'dann geht automatisch eine Mail raus': Policy *Bei Auftragsbestätigung Mail senden*?" |
| Voraussetzung | Command setzt Prüfung voraus | "Was muss zutreffen, damit *Auftrag freigeben* möglich ist?" |
| Frist/Zeit | Zeitbezogene Auslöser | "Gibt es Fristen oder Zeitauslöser, z. B. Erinnerung nach 14 Tagen?" |

## Runde 4: Read Models und Daten

| Heuristik | Signal | Beispielfrage |
|---|---|---|
| Entscheidung ohne Daten | Command braucht Wissen | "Was muss der Sachbearbeiter sehen, bevor er *Auftrag freigeben* ausführt?" |
| Daten ohne Herkunft | Wird gelesen, nirgends erzeugt | "RM-003 zeigt *Lieferstatus*. Wo entsteht diese Information?" |
| Daten ohne Besitzer | Mehrere Prozesse ändern dieselben Daten | "Wer darf *Kundenadresse* ändern, Vertrieb, Buchhaltung oder beide?" |
| Berechtigung | Sichtbarkeit unklar | "Dürfen alle Rollen das Read Model sehen?" |

## Runde 5: Cluster und Grenzen

| Heuristik | Signal | Beispielfrage |
|---|---|---|
| Sprachkonflikt | Gleicher Begriff, verschiedene Bedeutung | "*Kunde* in Vertrieb und Buchhaltung: gleich oder verschieden? Vorschlag: zwei BCs mit eigener Sicht." |
| Änderungsgrund | Bereiche ändern sich aus verschiedenen Gründen | "Ändern sich Preislogik und Katalogpflege aus verschiedenen Gründen oder durch dieselbe Abteilung?" |
| Zuständigkeit | Verschiedene Teams/Abteilungen | "Wer ist fachlich für Zahlungsabwicklung zuständig? Dieselbe Abteilung wie für Bestellungen?" |
| Konsistenz | Was muss sofort konsistent sein | "Muss *Bestand reduziert* in derselben Transaktion wie *Bestellung bestätigt* passieren, oder darf es kurz verzögert sein?" |
| Kopplung | Viele Abhängigkeiten zwischen Clustern | "Cluster A und B haben 6 gemeinsame Events. Zusammenlegen oder Schnittstelle definieren?" |
| Alternative | BC-Kandidat braucht Gegenvorschlag | "Alternative zu BC-002: Vertrieb und Angebot als ein Kontext. Was spricht dagegen?" |

## Formulierungsregeln

- Eine Frage, ein Thema. Keine Doppelfragen.
- Den Default-Vorschlag so formulieren, dass "ok" reicht.
- Keine DDD-Begriffe in Fragen, die an den Kunden weitergegeben werden.
- Fragen, die sich aus vorhandenen Artefakten beantworten lassen, nicht stellen.
