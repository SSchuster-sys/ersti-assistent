# Ersti-Assistent (Power Automate + Dataverse)

Lernprojekt: Automatisierung der Vorbereitung einer Erstsemester-Einführungswoche (EET) an einer Fachschaft.
Ein zeitgesteuerter Power Automate Flow erkennt fällige Aufgaben, erzeugt Textentwürfe aus Vorlagen und meldet Fehler selbst.

> Status: Power Automate Teil fertig und getestet (Dezember 2026). Geplant: Anbindung an das Ticketsystem Zammad über REST API und ein KI-Agent, der Entwürfe vorschlägt (Mensch entscheidet und versendet).

## Problem

Für jede Einführungswoche fallen dieselben ca. 12 Aufgaben an: Räume buchen, Bibliothek und IT anschreiben, Tutorenverträge, Einkauf usw.
Jede Aufgabe hat eine feste Vorlaufzeit relativ zum Starttermin (z. B. "70 Tage vorher Raum buchen").
Bisher hing das an Erinnerung und alten Mails. Fristen gingen unter, Texte wurden jedes Semester neu geschrieben.

## Lösung im Überblick

```mermaid
flowchart LR
    T[Recurrence<br/>täglich 07:30] --> L[List rows<br/>Tasks mit Status Planned]
    L --> A{Apply to each}
    A --> G[Get a row by ID<br/>zugehöriges Event]
    G --> D[Due Date berechnen<br/>Start + Offset days]
    D --> C{Fällig in<br/>≤ 7 Tagen?}
    C -- ja --> M[Message anlegen]
    M --> E[Entwurf aus Vorlage<br/>Platzhalter ersetzen]
    E --> U[Task updaten<br/>Status Due, Draft, Due date]
    C -- nein --> A
    subgraph Catch [Scope Catch, läuft nur bei Fehler]
      F[fehlgeschlagene Action finden] --> N[Fehlermeldung mit Lauf-Link] --> X[Terminate Failed]
    end
```

## Datenmodell (Dataverse, Solution `Ersti`, Präfix `ersti`)

| Tabelle | Zweck | Wichtige Spalten |
|---|---|---|
| **Event** | Eine Einführungswoche | `ersti_start` (Date only), `ersti_semester`, `ersti_phase` (Choice: Running, Planned, Done) |
| **Task** | Wiederkehrende Aufgabe | `ersti_event` (Lookup auf Event), `ersti_offsetdays` (z. B. -70), `ersti_type` (Mail, Booking, Shopping, Other), `ersti_taskstatus` (Planned, Due, Draft ready, Done), `ersti_template`, `ersti_draft`, `ersti_duedate`, `ersti_ownerrole` |
| **Message** | Protokoll aller Meldungen des Flows, inkl. Fehlermeldungen | `ersti_name` |

Beispieldaten: [`data/Task_Seed_EET_SoSe27.csv`](data/Task_Seed_EET_SoSe27.csv) (Zuständigkeiten nur als Rollen).

## Designentscheidungen

1. **Single source of truth für Termine.** Der Starttermin steht genau einmal in der Event-Tabelle. Tasks speichern nur ihren Abstand in Tagen (`Offset days`). Verschiebt sich die Woche, ändert man ein Feld statt zwölf.
2. **Filter an der Quelle.** `List rows` holt per OData Filter nur Tasks mit Status Planned (`ersti_taskstatus eq 182510000`), statt alle Zeilen zu laden und im Flow auszusortieren. Weniger Daten, weniger Schleifendurchläufe.
3. **Idempotenz über die Statusspalte.** Nach einer Meldung setzt der Flow den Status auf Due. Der nächste tägliche Lauf findet die Aufgabe nicht mehr, es gibt also keine doppelten Meldungen, egal wie oft der Flow läuft.
4. **Keine fest codierten Werte.** Datum und Semester im Entwurf kommen aus der Event-Zeile (verschachteltes `replace` auf `{{EET_START}}` und `{{SEMESTER}}`). Der gleiche Flow funktioniert für jedes Semester.
5. **Vorlage wird nie überschrieben.** Der fertige Text landet in `ersti_draft`, die Vorlage in `ersti_template` bleibt unverändert und wiederverwendbar.
6. **Human in the loop.** Der Flow erstellt nur Entwürfe. Versendet wird immer von einem Menschen.
7. **Fehler werden gemeldet, nicht verschwiegen.** Try/Catch mit zwei Scopes: Catch läuft nur, wenn Try fehlschlägt (*Configure run after: has failed*), sucht über `result('Try')` und `Filter array` die fehlgeschlagene Action, schreibt Name, Fehlertext und einen direkten Link zum Lauf in die Message-Tabelle und beendet den Lauf mit *Terminate: Failed*, damit er in der Run History rot bleibt.
8. **Alles in einer Solution.** Tabellen, Flow und Connection Reference liegen in der Solution `Ersti` und sind als Ganzes exportierbar (ALM: Dev, Test, Prod).

## Kernausdrücke

```text
# Fälligkeitsdatum
addDays(outputs('Get_a_row_by_ID')?['body/ersti_start'],
        items('Apply_to_each')?['ersti_offsetdays'], 'yyyy-MM-dd')

# Bedingung: fällig in den nächsten 7 Tagen (ISO Datum ist als Text sortierbar)
lessOrEquals(outputs('Due_Date'), formatDateTime(addDays(utcNow(), 7), 'yyyy-MM-dd'))

# Entwurf aus Vorlage
replace(replace(items('Apply_to_each')?['ersti_template'],
  '{{EET_START}}', formatDateTime(outputs('Get_a_row_by_ID')?['body/ersti_start'], 'dd.MM.yyyy')),
  '{{SEMESTER}}', outputs('Get_a_row_by_ID')?['body/ersti_semester'])
```

## Repository

```text
solution/Ersti_1_0_0_1.zip        importierbare Solution (unmanaged)
solution/src/                     entpackter Inhalt zum Lesen im Browser
  Workflows/Flow1_FaelligeAufgabe.json   Flow Definition
  customizations.xml              Tabellen, Spalten, Choices
  solution.xml                    Solution Manifest
data/Task_Seed_EET_SoSe27.csv     Beispielaufgaben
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
