# Grundsätzliches zum Aufbau der Seiten von musdb

musdb ist im Kern eine Anwendung zum Verwalten von Datensätzen: Entitäten werden angelegt, bearbeitet und in Übersichtsseiten aufgelistet. Diese drei Grundoperationsgruppen entsprechen drei Seitenformen: Seiten zum Hinzufügen neuer Datensätze, Bearbeitungsseiten zum Anzeigen und Ändern eines bestehenden Datensatzes sowie Übersichtsseiten, über die Datensätze gefunden und gesichtet werden. Die Grundstruktur dieser Seiten ist fest vorgegeben und ändert sich nicht mit den persönlichen Einstellungen; innerhalb dieser Struktur ist die Oberfläche jedoch flexibel und zeigt je nach Berechtigungen und Einstellung nur die Funktionen an, die tatsächlich genutzt werden können. Im Folgenden wird der grundsätzliche Seitenaufbau vorgestellt; die einzelnen Funktionen, die in diesen Flächen untergebracht sind, werden auf den Seiten zur Benutzeroberfläche beschrieben.

## Anlegen neuer Datensätze

Eine Seite zum Hinzufügen besteht allein aus dem Formular mit den Eingabefeldern des neuen Datensatzes, das den vollständigen verfügbaren Bildschirmraum nutzt. Damit unterscheidet sich die Seite zum Hinzufügen vom Aufbau von Bearbeitungs- und Übersichtsseiten, die beide über eine Seitenspalte links und einen Hauptbereich rechts verfügen.

![Formular zum Anlegen einer Objektgruppe mit zwei Eingabefeldern und dem Knopf „Abspeichern“](../../assets/musdb/ui/seitenaufbau/Objektgruppe-Hinzufuegen.webp)

## Aufbau von Bearbeitungsseiten

Eine Bearbeitungsseite ruft einen einzelnen Datensatz auf. Sie wird über die zugehörige Übersichtsseite erreicht: Ein Klick auf einen Eintrag in einer Übersicht öffnet die Bearbeitungsseite des entsprechenden Datensatzes.

![Bearbeitungsseite einer Sammlung mit Seitenspalte links, Reitern und Formularfeldern im Hauptbereich](../../assets/musdb/ui/seitenaufbau/Bearbeitungsseite.webp)

Die Bearbeitungsseite ist in zwei Flächen gegliedert:

- **Seitenspalte links** — Über die Seitenspalte werden verschiedene Aktionen am Datensatz vorgenommen. Welche Bereiche die Spalte enthält, kann abweichen: In den meisten Fällen sind Optionen, Interaktionen, Aktionen und verknüpfte Datensätze vorhanden, es können aber zusätzliche Bereiche hinzukommen oder einzelne fehlen — eine Objektseite etwa hat keinen Bereich für verknüpfte Datensätze.
- **Hauptbereich rechts** — Der Hauptbereich zeigt den Inhalt des gerade aufgerufenen Datensatzes. Oben steht der Kopfbereich (Header): Ganz links wird der Titel des Datensatzes angezeigt, rechts ein Bild des Datensatzes oder — falls noch kein Bild hinterlegt ist — ein Platzhalter dafür. Der Hintergrund dieses Kopfbereichs ist eine geblurrte Version des Bildes. Unterhalb des Headers ist der Datensatz in mehrere Reiter gegliedert, über die die Abschnitte des Datensatzes gewechselt wird; der jeweils aktive Reiter zeigt die zugehörigen Felder und Inhalte.

Die im Kopfbereich und in der Seitenspalte untergebrachten einzelnen Funktionen werden auf den Seiten der jeweiligen Art von Einträgen beschrieben: die Funktionen rund um Objekte zum Beispiel auf den Seiten zu Objekten, die rund um Objektgruppen auf den Seiten zu Objektgruppen und so weiter.

## Aufbau von Übersichtsseiten

Übersichtsseiten listen mehrere Datensätze auf, etwa Objekte, Sammlungen oder Objektgruppen. Auch sie sind in eine Seitenspalte links und einen Hauptbereich rechts gegliedert.

- **Seitenspalte links** — Über die Seitenspalte werden Suchfilter gesetzt, mit denen die in der Übersicht angezeigten Datensätze eingegrenzt werden. Zusätzlich können in der Seitenspalte weitere Funktionen eingeblendet werden, etwa zur Anzeige von Hierarchien.
- **Hauptbereich rechts** — Im Hauptbereich steht oben ein Header, der für jede Übersichtsseite vorhanden ist: In seiner Mitte wird die Anzahl der gefundenen Treffer angezeigt, daneben befinden sich die Symbole zum Umschalten der Ansichtsform. Der Hauptbereich zeigt den Inhalt der aktuellen Übersicht.

Unten rechts in der Übersicht befindet sich eine +-Schaltfläche, über die ein neuer Datensatz angelegt wird. Die Schaltfläche erscheint nur, wenn der aktuelle Benutzer die entsprechenden Rechte hat; sie öffnet die Seite zum Hinzufügen des jeweiligen Datensatztyps.

Ein Klick auf einen Eintrag in einer Übersicht öffnet die Bearbeitungsseite des entsprechenden Datensatzes.

### Ansichten der Übersichtsseiten

Jede Übersicht kann in drei Ansichten eingesehen werden: als Liste, als Grid oder als Tabelle. Diese sind umschaltbar über die Symbole im Header des Hauptbereichs neben der Anzahl der Treffer.

Liste — Die Listendarstellung zeigt die gefundenen Datensätze als kompakte Einträge mit Titel und Bild.

![Übersichtsseite „Sammlungen“ in der Listenansicht mit Suchfiltern in der Seitenspalte](../../assets/musdb/ui/seitenaufbau/Uebersicht-Liste.webp)

Grid — Die Grid-Ansicht stellt jeden Datensatz als Kachel mit Bild und Titel dar.

![Übersichtsseite „Sammlungen“ in der Grid-Ansicht mit Kacheln und Statusanzeige](../../assets/musdb/ui/seitenaufbau/Uebersicht-Grid.webp)

Tabelle — Die Tabellenansicht zeigt die Datensätze als Zeilen mit Spalten, etwa für Identifier und Titel.

![Übersichtsseite „Sammlungen“ in der Tabellenansicht mit den Spalten ID, Name der Sammlung und Veröffentlicht](../../assets/musdb/ui/seitenaufbau/Uebersicht-Tabelle.webp)