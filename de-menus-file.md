# Menü Datei

Im Menü Datei geht es darum, Dokumente in den Editor zu holen und wieder hinaus: erstellen, öffnen, speichern, drucken und schließen. Es öffnet und speichert außerdem Projekte und Sitzungen, sodass eine ganze Arbeit mit einem Befehl zurückkommt. Die angezeigten Tastenkürzel sind die Voreinstellungen; unter **Extras > Optionen > Allgemein > Tastatur** können Sie sie ändern.

![Das Menü Datei](images/de/images/menus/file.png)

### Neu
**Neu > Standard** (Strg+N) öffnet ein leeres Dokument mit dem Schema aus **Extras > Optionen > Dateien > Neue Dateien**, einfacher Text, solange Sie das nicht ändern; die darunter aufgeführten Schemata beginnen ein Dokument, das schon etwa als Python oder HTML hervorgehoben ist. **Neu > Projekt** legt ein Projekt in einem Ordner Ihrer Wahl an und zeigt auf Wunsch die Dateien des Ordners als magischen Ordner ([Neues Projekt](de-dialogs-new-project)), und **Neu > Projektgruppe** schließt die offenen Projekte und beginnt eine leere Gruppe. Was Projekte und Gruppen sind, erklärt [Projekte](de-guides-projects).

### Öffnen
**Öffnen** (Strg+O) öffnet eine oder mehrere Dateien; die Kodierung wird automatisch erkannt, und liegt die Erkennung daneben, wählen Sie im Dialog in der Liste **Kodierung** eine andere ([Öffnen und Speichern](de-dialogs-open-save)). **Projekt(e) öffnen** fügt Projekte (`.pnproj`) oder eine Projektgruppe (`.ppg`) zum [Bereich Projekte](de-panes-projects) hinzu, während **Arbeitsbereich öffnen** eine Projektgruppe anstelle der gerade offenen Projekte öffnet.

### Zurücksetzen
**Zurücksetzen** verwirft nach einer Rückfrage Ihre Änderungen und lädt das Dokument neu von der Festplatte. Bei einem Dokument, das nie gespeichert wurde, ist der Befehl ausgegraut.

### Speichern
**Speichern** (Strg+S) schreibt das Dokument in seine Datei, **Speichern unter** speichert es unter einem neuen Namen, und **Alles speichern** (Strg+Umschalt+S) speichert jedes Dokument mit ungespeicherten Änderungen. **Arbeitsbereich speichern unter** speichert die offenen Projekte als Projektgruppe, sodass **Arbeitsbereich öffnen** sie alle gemeinsam zurückholt. In einem Vergleichsfenster schreibt **Speichern** die geänderte Seite zurück in ihre Datei.

### Kodierung und Export
Das Häkchen unter **Kodierung** zeigt, wie das aktive Dokument gespeichert ist, und eine andere Wahl ändert, wie es beim nächsten Speichern geschrieben wird; der Text selbst bleibt gleich, aber das Dokument gilt bis dahin als geändert. **UTF-8** ist heute die übliche Wahl, **UTF-8 mit BOM** fügt eine Bytereihenfolge-Markierung hinzu, die manche Windows-Programme erwarten, **UTF-16 Big Endian** und **UTF-16 Little Endian** speichern zwei Bytes pro Zeichen, und **ANSI** ist der alte Ein-Byte-Zeichensatz, der nicht jedes Zeichen aufnehmen kann, deshalb werden Sie vorher gewarnt. Die Anleitung [Kodierungen](de-guides-encodings) erklärt sie im Einzelnen. **Exportieren > Als RTF** und **Exportieren > Als HTML** speichern eine Kopie des Dokuments mit seinen Farben, für eine Textverarbeitung oder eine Webseite.

### Neu interpretieren als
**Kodierung > Neu interpretieren als** liest die Bytes der Datei noch einmal in einer anderen Kodierung, wenn der Text falsch gelesen wurde: Eine UTF-8-Datei, die als ANSI angezeigt wird, hat `Ã©`, wo `é` hingehört, und **Als UTF-8 neu interpretieren** behebt das. Anders als die Einträge oben ändert das den Text und behält die Bytes; es wird zur Kodierung des Dokuments, und Strg+Z holt den alten Text zurück. Siehe [Die Bytes ansehen](de-guides-byte-view).

### Schreibschutz und Eigenschaften
**Schreibschutz** sperrt das Dokument im Editor gegen Änderungen, damit Sie es nicht versehentlich bearbeiten; die Datei auf der Festplatte bleibt unberührt, und erneutes Wählen des Befehls hebt die Sperre auf. **Eigenschaften** (Alt+Enter) zeigt Speicherort, Größe sowie Zeilen-, Zeichen- und Wortzahl der Datei und lässt Sie Schema, Zeilenenden, Kodierung und Tabulatorbreite ändern ([Dateieigenschaften](de-dialogs-file-properties)).

### Schließen
**Schließen** (Strg+W oder Strg+F4) schließt das aktive Dokument und **Alle schließen** jedes Dokument, wobei für alle ungespeicherten Änderungen nur einmal in der Liste [Geänderte speichern](de-dialogs-save-modified) gefragt wird. **Projekt(e) schließen** schließt die offenen Projekte und fragt vorher nach, wenn eines ungespeicherte Änderungen hat.

### Drucken
**Drucken** (Strg+P) druckt das Dokument mit seinen Farben; ist Text markiert, können Sie nur die Auswahl drucken. **Drucker einrichten** legt Papier, Ränder, Kopf- und Fußzeile fest ([Seite einrichten](de-dialogs-page-setup)).

### Zuletzt geöffnete Dateien und Sitzungen
**Zuletzt geöffnete Dateien** und **Zuletzt geöffnete Projekte** listen auf, was Sie zuletzt geöffnet haben; wählen Sie einen Eintrag, um ihn erneut zu öffnen. Eine Sitzung merkt sich Ihre offenen Fenster, deren Anordnung und jeden ungespeicherten Text, und mit benannten Sitzungen wechseln Sie zwischen getrennten Arbeiten: **Sitzungen > Sitzung speichern unter** speichert das gerade Geöffnete unter einem Namen, **Sitzung öffnen** wechselt zu einer gespeicherten (Ihre letzten Sitzungen stehen unter den Befehlen), und **Sitzung schließen** speichert die aktuelle Sitzung und schließt ihre Fenster. Siehe [Sitzungen](de-guides-sessions).

### Beenden
**Beenden** (Alt+F4) beendet PN-Qt, ohne nach ungespeicherten Änderungen zu fragen: Sie bleiben erhalten und kommen beim nächsten Start zurück. Möchten Sie lieber für jede Datei gefragt werden, stellen Sie das unter **Extras > Optionen > Allgemein > Sitzung** ein. **Beenden und Ungespeichertes verwerfen** beendet das Programm und verwirft nach einer einzigen Rückfrage alle ungespeicherten Änderungen, sodass die Dateien so zurückkommen, wie sie auf der Festplatte liegen.
