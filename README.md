# Ersti-Assistent (Power Automate + Dataverse)

Lernprojekt: Automatisierung der Vorbereitung einer Erstsemester-Einführungswoche (EET) an einer Fachschaft.
Ein zeitgesteuerter Power Automate Flow erkennt fällige Aufgaben, erzeugt Textentwürfe aus Vorlagen und meldet Fehler selbst.

> Status: Power Automate Teil fertig und getestet (Dezember 2026). Geplant: Anbindung an das Ticketsystem Zammad über REST API und ein KI-Agent, der Entwürfe vorschlägt (Mensch entscheidet und versendet).

## Problem

Für jede Einführungswoche fallen dieselben ca. 12 Aufgaben an: Räume buchen, Bibliothek und IT anschreiben, Tutorenverträge, Einkauf usw.
Jede Aufgabe hat eine feste Vorlaufzeit relativ zum Starttermin (z. B. "70 Tage vorher Raum buchen").
Bisher hing das an Erinnerung und alten Mails. Fristen gingen unter, Texte wurden jedes Semester neu geschrieben.

## Lösung im Überblick (BPMN)

![Prozess Flow 1 als BPMN Diagramm](docs/flow_bpmn.svg)

Die Datenspeicher sind die drei Dataverse Tabellen der Solution `Ersti` (Präfix `ersti`): **Event** (eine Einführungswoche mit Starttermin), **Task** (wiederkehrende Aufgabe mit Abstand in Tagen, Vorlage und Status) und **Message** (Protokoll aller Meldungen des Flows). Beispieldaten: [`data/Task_Seed_EET_SoSe27.csv`](data/Task_Seed_EET_SoSe27.csv).

## Designentscheidungen

1. **Single source of truth für Termine.** Der Starttermin steht genau einmal in der Event-Tabelle. Tasks speichern nur ihren Abstand in Tagen (`Offset days`). Verschiebt sich die Woche, ändert man ein Feld statt zwölf.
2. **Filter an der Quelle.** `List rows` holt per OData Filter nur Tasks mit Status Planned (`ersti_taskstatus eq 182510000`), statt alle Zeilen zu laden und im Flow auszusortieren. Weniger Daten, weniger Schleifendurchläufe.
3. **Idempotenz über die Statusspalte.** Nach einer Meldung setzt der Flow den Status auf Due. Der nächste tägliche Lauf findet die Aufgabe nicht mehr, es gibt also keine doppelten Meldungen, egal wie oft der Flow läuft.
4. **Keine fest codierten Werte.** Datum und Semester im Entwurf kommen aus der Event-Zeile (verschachteltes `replace` auf `{{EET_START}}` und `{{SEMESTER}}`). Der gleiche Flow funktioniert für jedes Semester.
5. **Vorlage wird nie überschrieben.** Der fertige Text landet in `ersti_draft`, die Vorlage in `ersti_template` bleibt unverändert und wiederverwendbar.
6. **Human in the loop.** Der Flow erstellt nur Entwürfe. Versendet wird immer von einem Menschen.
7. **Fehler werden gemeldet, nicht verschwiegen.** Try/Catch mit zwei Scopes: Catch läuft nur, wenn Try fehlschlägt (*Configure run after: has failed*), sucht über `result('Try')` und `Filter array` die fehlgeschlagene Action, schreibt Name, Fehlertext und einen direkten Link zum Lauf in die Message-Tabelle und beendet den Lauf mit *Terminate: Failed*, damit er in der Run History rot bleibt.
8. **Alles in einer Solution.** Tabellen, Flow und Connection Reference liegen in der Solution `Ersti` und sind als Ganzes exportierbar (ALM: Dev, Test, Prod).

## Repository

```text
solution/Ersti_1_0_0_1.zip        importierbare Solution (unmanaged)
solution/src/                     entpackter Inhalt zum Lesen im Browser
  Workflows/Flow1_FaelligeAufgabe.json   Flow Definition
  customizations.xml              Tabellen, Spalten, Choices
  solution.xml                    Solution Manifest
data/Task_Seed_EET_SoSe27.csv     Beispielaufgaben
docs/flow_bpmn.svg                BPMN Diagramm
docs/screenshots/                 Screenshots des Flows
```

**Import:** Power Apps (make.powerapps.com), Solutions, Import solution, `solution/Ersti_1_0_0_1.zip` wählen, Dataverse Verbindung zuordnen.

## Screenshots

| | |
|---|---|
| ![Flow Übersicht](docs/screenshots/01_flow_uebersicht.png) | ![Run mit Ergebnis](docs/screenshots/02_run_erfolgreich.png) |
| ![Task Tabelle](docs/screenshots/03_task_tabelle.png) | ![Fehlermeldung aus Catch](docs/screenshots/04_catch_meldung.png) |

## Grenzen und nächste Schritte

* Entwickelt in einer Power Platform Developer Umgebung. Das Event ist fiktiv vorbereitet, echte Mails werden nicht versendet.
* Die Fehlermeldung landet in einer Tabelle, noch nicht als Push oder Mail.
* Kein eigener Test-Umgebungs-Durchlauf, Tests liefen über manuelle Testzeilen in Dev.
* Geplant: Entwürfe als interne Notiz in ein Zammad Ticket schreiben (REST API, Token nur in `.env`), Statusbericht pro Woche, KI-Agent mit strukturierter JSON Ausgabe und Guardrails.

## Technologien

Power Automate (Cloud Flow, Recurrence, Scopes, Expressions), Microsoft Dataverse (Tabellen, Lookup, Choice, OData Filter), Power Platform Solutions (Export, ALM).
