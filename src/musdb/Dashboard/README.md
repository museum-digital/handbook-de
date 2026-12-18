# Dashboard

Das Dashboard ist die Startseite von *musdb*.

![Das Dashboard von musdb](../../assets/musdb/Dashboard/dashboard_start.webp "Das Dashboard von musdb")

Die Navigation des Dashboards ist in der linken Spalte zusammengefasst. Sie ist in mehrere Abschnitte gegliedert:

- **Start**: Die Startseite mit einem Überblick über die eigenen Daten und Neuigkeiten aus dem museum-digital-Umfeld.
- **Eigene Nutzung von musdb**: Derzeit nur "Letzte eigene Änderungen" – eine Chronik der zuletzt von Ihnen vorgenommenen Bearbeitungen.
- **Überblick / Institution**: Statistische Auskünfte über die Daten des eigenen Museums bzw. der eigenen Institution ("Datenbankinhalte der Institution" und "Kontrollierte Vokabulare").
- **Überblick / Allgemein**: Statistiken über die gesamte Instanz bzw. über museum-digital insgesamt ("Publizierte Datenbankinhalte in dieser Instanz", "Veröffentlichte Datenbankinhalte bei museum-digital" und "Kontrollierte Vokabulare").
- **Mehr**: Der Punkt "Über" mit Kontaktmöglichkeiten und weiterführenden Links.

Die einzelnen Seiten des Dashboards werden im Folgenden vorgestellt.

## Start

Die Startseite ("Start") zeigt zunächst eine Übersicht über die durch den aktuell angemeldeten User abrufbaren Daten ("Sie haben Zugriff auf").

Darunter finden sich Neuigkeiten und Ankündigungen: Der Feed wird aus dem Blog von museum-digital gelesen. Ausgelesen werden einerseits Einträge aus den Kategorien zur aktuell genutzten Instanz – also regionale Nachrichten – sowie aus der Kategorie zur Entwicklung des Programms selbst.

## Letzte eigene Änderungen

Unter "Eigene Nutzung von musdb" finden sich die "Letzten eigenen Änderungen". Hier werden die zuletzt durch das aktuelle Benutzerkonto in musdb durchgeführten Änderungen an Daten in musdb chronologisch aufgelistet – inkl Informationen zu Art des Eintrags (Objekt, Leihverkehr, Ausstellung, Sammlung …), dem betroffenen Datenteil (z. B. "Basisinformation", "Hierarchie", "Checkliste") und dem Zeitstempel der Änderung. Ein Vorschaubild hilft dabei, die bearbeiteten Objekte schneller wiederzuerkennen.

![Letzte eigene Änderungen](../../assets/musdb/Dashboard/letzte_eigene_aenderungen.webp "Die letzten eigenen Änderungen")

## Datenbankinhalte der Institution

Der erste Punkt unter "Überblick / Institution" zeigt die Entwicklung der Inhaltsmengen Ihrer Institution als Zeitreihendiagramm. Standardmäßig werden die Objekte und die veröffentlichten Objekte ("Objekte (Veröffentlicht)") miteinander verglichen; so lässt sich ablesen, wie viele der erfassten Objekte denn auch in der öffentlichen Ausgabe sichtbar sind.

![Datenbankinhalte der Institution](../../assets/musdb/Dashboard/datenbankinhalte_institution.webp "Datenbankinhalte der Institution")

Unterhalb der Grafik lässt sich über eine große Auswahl an Kontrollkästchen festlegen, welche weiteren Kriterien visualisiert werden – u. a.:

- Sammlungen, Objekte, Bilder ("images"), Ressourcen ("resources") – jeweils auch als veröffentlichte Varianten,
- Literaturnachweise, Termine, Objektgruppen, Podcast-Folgen, Leihverkehre, Kontakte,
- Verknüpfungen, Annotationen auf Institutionsebene bzw. auf Benutzerebene,
- Objektzustand ("object_condition"), Provenienzberichte ("provenance_reports"), Ereignisse ("events") und FAQ-Einträge,
- Benutzerstatistiken (z. B. "Benutzer, die sich in letzten 30 Tagen eingeloggt haben", "Benutzer mit Zwei-Faktor-Authentifizierung"),
- Auswertungen zur Online-Nutzung (Besucher, Absprünge, Referrer, Performance-Kennzahlen) sowie
- Durchschnittswerte der Datenqualität ("avg_puqi").

Beim Überfahren der Linien in der Grafik werden die exakten Werte angezeigt. Über die Schaltfläche "Export" kann die Grafik gesichert werden.

![Auswahl der Kriterien](../../assets/musdb/Dashboard/datenbankinhalte_institution_kriterien.webp "Auswahl der zu visualisierenden Kriterien")

## Kontrollierte Vokabulare (Institution)

Diese Seite gibt Aufschluss darüber, wie stark die kontrollierten Vokabulare von der eigenen Institution genutzt werden. Oben werden die Anzahl der benutzten Einträge aus den vier kontrollierten Bereichen – Akteure, Ortsangaben, Zeitbegriffe und Schlagworte – beziffert.

Darunter zeigt das Balkendiagramm den "Anreicherungs-Status für Einträge des Museums": Für jeden der vier Vokabularbereiche wird die Gesamtzahl der verwendeten Einträge (blau) der Zahl der tatsächlich kontrollierten, d. h. mit museum-digital verknüpften Einträge (rot) gegenübergestellt. Große Abweichungen zwischen beiden Balken sind ein Hinweis darauf, dass viele frei formulierte Begriffe noch nicht mit den kontrollierten Vokabaren in Verbindung gebracht wurden.

![Kontrollierte Vokabulare der Institution](../../assets/musdb/Dashboard/kontrollierte_vokabulare_institution.webp "Kontrollierte Vokabulare der Institution")

## Publizierte Datenbankinhalte in dieser Instanz

Ähnlich wie bei den "Datenbankinhalten der Institution" wird hier die Entwicklung der *veröffentlichten* Inhalte der gesamten Instanz gezeigt, zu der Sie gehören. Im Titel der Seite ist die betreffende Instanz benannt (z.B. `collectors.museum-digital.de`). Auch hier lassen sich über Kontrollkästchen die anzuzeigenden Kriterien wählen – in der Regel die veröffentlichten Inhaltsmengen wie Museen, Sammlungen, Objekte, Bilder, Literaturnachweise, Termine, Objektgruppen und Verknüpfungen.

![Publizierte Datenbankinhalte in dieser Instanz](../../assets/musdb/Dashboard/publizierte_inhalte_instantz.webp "Publizierte Datenbankinhalte in dieser Instanz")

![Auswahl der Kriterien](../../assets/musdb/Dashboard/publizierte_inhalte_instantz_kriterien.webp "Auswahl der zu visualisierenden Kriterien")

## Veröffentlichte Datenbankinhalte bei museum-digital

Nochmals abgestuft zeigt diese Seite die Entwicklung der veröffentlichten Inhalte bei museum-digital insgesamt – also über alle Instanzen und Museen hinweg. Ein Vergleich mit den Vorherigen erlaubt es, den eigenen Beitrag zur Gesamtmenge einzuordnen.

![Veröffentlichte Datenbankinhalte bei museum-digital](../../assets/musdb/Dashboard/veroeffentlichte_inhalte_museum-digital.webp "Veröffentlichte Datenbankinhalte bei museum-digital")

## Kontrollierte Vokabulare (Überblick / Allgemein)

Die zweite Seite "Kontrollierte Vokabulare" – diesmal unter "Überblick / Allgemein" – zeigt dieselben Kennzahlen wie die Institutionsseite, aber für die gesamte Datenbank: die Gesamtzahl der Einträge in den kontrollierten Vokabaren (Akteure, Ortsangaben, Zeitbegriffe, Schlagworte) sowie den "Anreicherungs-Status (gesamt)" im Balkendiagramm. So lässt sich der Anreicherungsgrad der eigenen Institution mit dem der Gesamtdatenbank vergleichen.

![Kontrollierte Vokabulare gesamt](../../assets/musdb/Dashboard/kontrollierte_vokabulare_gesamt.webp "Kontrollierte Vokabulare gesamt")

![Anreicherungs-Status gesamt](../../assets/musdb/Dashboard/anreicherungs_status_gesamt.webp "Anreicherungs-Status (gesamt)")

## Über

Unter "Mehr" > "Über" finden sich zwei Spalten:

- **Frage an**: Eine Liste von Ansprechpartnerinnen und Ansprechpartnern von museum-digital mit ihrer Rolle (z. B. "Normdaten und Ansprechpartner für Allgemeines", "Entwickler/Developer") und ihren E-Mail-Adressen. Über diese Adresse können Sie direkt Fragen zum System oder zu den Daten stellen.
- **Links**: Weiterführende Links zu [md:term](https://term.museum-digital.de/) (Browser und APIs für die kontrollierten Vokabulare), diesem Handbuch, der Website www.museum-digital.org sowie dem Blog und Forum von museum-digital.

![Über](../../assets/musdb/Dashboard/ueber.webp "Über")
