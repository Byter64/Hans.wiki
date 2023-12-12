Dieser Artikel beschreibt die Funktionsweise des Assemblers, des Linkers und des Loaders.
Für die Programmiersprache siehe [Assemblersprache](https://github.com/Byter64/Hans/wiki/Assemblersprache).

# Assembler
Der Assembler nimmt eine Textdatei und gibt eine Objektdatei-ähnliches Format aus, welches vom Linker weiterverarbeitet wird. 

Er ist mithilfe von Frank Willes [vasm](http://sun.hasenbraten.de/vasm/) geschrieben. Wir haben hier nur den Code für den prozessorspezifischen Teil und das Ausgabeformat geschrieben.

## Nutzung
Der Assembler befindet sich im "Assembler" Ordner. Er muss über die Kommandozeile ausgeführt werden mit folgendem Befehl:
```vasm Eingabe.Endung -Fhans -o Ausgabe.out ```
Wobei Eingabe.Endung die Textdatei samt Endung ist, die assembliert werden soll, und Ausgabe.out der Name der Ausgabedatei ist. "-o Ausgabe.out" kann auch weggelassen werden. Hierbei wird der Ausgabename automatisch zu "a.out" gesetzt.

# Linker

# Loader