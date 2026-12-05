# Hervorhebungsmuster

Färbt die Zeilen einer verfolgten Datei, die zu Mustern passen, sodass die Zeilen, auf die es Ihnen ankommt, auffallen, während das Log vorbeiläuft: `error|exception` in Rot, `user=alice` in Gelb. Sie öffnen den Dialog mit **Hervorhebungen...** in der Leiste eines Fensters unter **Ansicht > Datei verfolgen**; die Muster werden für diese Datei gespeichert und sind beim nächsten Verfolgen wieder da. Siehe [Logdateien und Änderungen verfolgen](de-guides-follow-mode).

![Der Dialog Hervorhebungsmuster](images/de/images/dialogs/highlight-patterns.png)

### Muster und Farben
Jede Zeile ist ein Muster mit seiner Farbe. Muster sind [reguläre Ausdrücke](de-guides-regular-expressions) und beachten keine Groß-/Kleinschreibung; eine Zeile erhält die Farbe des ersten Musters, das passt. **Hinzufügen** fügt eine Zeile hinzu, in die Sie ein Muster eingeben, die Farbschaltfläche daneben wählt eine andere Farbe, und **Entfernen** löscht die ausgewählte Zeile.
