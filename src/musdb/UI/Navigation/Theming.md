Theming
=======

musdb unterstützt Theming: Bestimmte Komponenten der Benutzeroberfläche
lassen sich neu gestalten, oder es wird ein alternatives Farbschema
geladen. Das Theming ist für alle Nutzer und Nutzerinnen verfügbar,
unabhängig von der Benutzerrolle.

Die Anpassungen sind in zwei Gruppen geteilt:

- **Layout-Komponenten**: kleine Anpassungen an vorgegebenen Komponenten
  der Oberfläche. Jede Layout-Komponente fügt ein kleines CSS-Snippet ein,
  das der Bezeichnung entsprechend Änderungen an der Darstellung
  vornimmt. Mehrere Layout-Komponenten können gleichzeitig ausgewählt und
  miteinander kombiniert werden.
- **Farbschemata**: Ein Farbschema überschreibt die reguläre Farbauswahl
  in musdb vollständig. Zu jedem Zeitpunkt kann deshalb nur ein
  Farbschema aktiv sein.

Aufruf
------

Das Theming wird über das Profilbild bzw. das Account-Symbol in der
Navigationsleiste aufgerufen: fährt die Maus über das Symbol, erscheint
ein Menü, in welchem die Option „Theming" ausgewählt wird.

![Das über das Profilbild geöffnete Menü mit der Option „Theming"](../../../assets/musdb/navigation/theming/profilmenue-theming.png)

Beim Auswählen von „Theming" öffnet sich ein Overlay mit der Überschrift
„Theming". Darin steht das Angebot von musdb, einerseits Anpassungen des
Layouts aktivieren zu lassen und andererseits alternative Farbschemata zu
laden; mehrere Layout-Anpassungen können gleichzeitig ausgewählt und
dann miteinander kombiniert werden.

Das Overlay ist in die Abschnitte „Layout" und „Farbe" gegliedert, dazu
kommt ein Hinweisblock „Notiz".

Layout
------

Im Abschnitt „Layout“ werden die einzelnen Layout-Komponenten über
Umschalter aktiviert. Eine Betätigung des Umschalters aktiviert die
jeweilige Komponente, eine weitere Betätigung nimmt die Aktivierung
wieder zurück. Verfügbare
Layout-Komponenten (die Bezeichnungen geben an, welche Änderung an der
Darstellung vorgenommen wird):

- „Eckig"
- „Bilder im Grid eingefügt"
- „Hoher Kontrast für Icons"
- „Icon-Größe erhöhen"
- „Seitenpalte deutlicher getrennt"
- „Abschicken-Buttons auf voller Breite"
- „Erhöhte Minimal-Höhe für Textfelder"

![Das Theming-Overlay mit den Abschnitten „Layout" und „Farbe"](../../../assets/musdb/navigation/theming/theming-overlay.png)

Farbe
-----

Im Abschnitt „Farbe" wird über einen Umschalter jeweils ein Farbschema
gewählt. Da ein Farbschema die reguläre Farbauswahl vollständig
überschreibt, ist zu jedem Zeitpunkt nur ein Farbschema aktiv.
Verfügbare Farbschemata:

- „Solarized"
- „ThaiTone"
- „Traditional colors of Japan: red/violet series"
- „Traditional colors of Japan: blue/violet series"

Layout-Komponenten und Farbschema lassen sich miteinander kombinieren.

Notiz
-----

Der Hinweisblock „Notiz" weist darauf hin, dass die Auswahl der
optionalen Theming-Komponenten rein im Browser gespeichert wird. Ein
Leeren des Caches entfernt die Auswahl; diese kann später — oder auf
anderen Geräten — noch einmal getroffen werden müssen.