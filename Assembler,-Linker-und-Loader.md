Dieser Artikel beschreibt die Nutzung des Assemblers, des Linkers und des Loaders.
Für die Programmiersprache siehe [Assemblysprache](https://github.com/Byter64/Hans/wiki/Assemblysprache).

# Assembler
Der Assembler nimmt eine Textdatei und gibt eine Objektdatei-ähnliches Format aus, welches vom Linker weiterverarbeitet wird. 

Er ist mithilfe von Frank Willes [vasm](http://sun.hasenbraten.de/vasm/) geschrieben. Wir haben hier nur den Code für den prozessorspezifischen Teil und das Ausgabeformat geschrieben. Auf seine Seite findet sich vasms inklusive unseres Codes. Wer will kann dort das Projekt selber bauen oder einfach mit dem Code rumspielen.

## Assemblen über die Konsole
WICHTIG: Nur die Windows exe ist aktuell.

Der Assembler befindet sich im "Assembler" Ordner. Er wird über die Kommandozeile mit folgendem Befehl ausgeführt:
```vasm Eingabe.Endung -Fhans -o Ausgabe.out ```
Wobei _Eingabe.Endung_ die Textdatei samt Endung ist, die assembliert werden soll, und _Ausgabe.out_ der Name der Ausgabedatei ist. "-o Ausgabe.out" kann auch weggelassen werden. Hierbei wird der Ausgabename automatisch zu "a.out" gesetzt.

## Ausgabeformat des Assemblers

Das Ausgabeformat des Assemblers ist eine Eigenkreation. Es ist mitunter auf Lesbarkeit für den Menschen ausgelegt. Das Ausgabeformat hat die Endung .out. Unsere .out Dateien gliedern sich wie folgt.
### Symbole
Hier sind alle Symbole gelistet, die in einer Datei definiert oder verwendet wurden, außer Labels.
**_Hier fertig schreiben, wenn Linker und Programmbauer richtig funktioniert_**

1. Symbole: Unter diesem Punkt werden alle Konstanten zusammengefasst, also alle Symbole, die **keine** Labels darstellen. Falls der Wert eines verwendeten Symbols nicht in dieser Datei definiert wurde, wird der Wert mit einem Fragezeichen angegeben.
2. Abschnitte: Unter diesem Punkt werden alle in der Datei definierten Abschnitte aufgelistet. Jeder Abschnitt besteht aus drei Teilen: **Symbole** beinhaltet **alle** Symbole, die Labels darstellen und innerhalb dieses Abschnitts definiert sind. **Relokationen** beinhaltet alle Verwendungen von Symbolen, die nicht in dieser Datei definiert sind (siehe weiter unten [Relokationen](https://github.com/Byter64/Hans/wiki/Assembler,-Linker-und-Loader#Relokationen)). **Daten** beinhaltet den Programmcode dieses Abschnitts als Hexformat. Hierbei ist zu beachten, dass dieser Programmcode noch nicht funktionsfähig ist, falls noch Relokationen vorgenommen werden müssen.

### Relokationen
Eine Relokation meint hier das Einsetzen von Daten. Diese werden in der Assemblerausgabe aufgeschrieben, wenn der Assembler diese nicht selbst ausführen konnte (z.B. weil das dafür nötige Symbol dem Assembler nicht bekannt ist). Der Linker hat dann die Aufgabe, dies Daten zu ersetzen, da zur Linkzeit die Werte aller Symbole bekannt sein müssen. (Anmerkung: Dies ist bei uns nur möglich, weil wir wissen, an welcher Speicheradresse unser Programm geladen wird. Bei z.B. geläufigen Betriebssystemen wie Windows oder Linux, muss der Loader teilweise noch Daten ersetzen.)

Eine Relokation trägt folgende Daten:
1. Den Index des (32-Bit) Bytes im Datenstring (Byteoffset)
2. Den Bitoffset innerhelb des Bytes (nach Bigendian, ein Bitoffest von 0 bedeutet, dass das Ersetzen beim linkesten (=höchstwertigsten) Bit beginnt)
3. Die Anzahl der Bits, die ersetzt werden sollen
4. Eine Bitmaske, die zusätzlich angibt, welche Bits ersetzt werden sollen
5. Ein zum Symbolwert zu addierender Wert, falls z.B. "Symbol + 10" im Assemblycode geschrieben steht 
6. Der Name des Symbols
7. Ob die Differenz zwischen dem Symbolwert und der Addresse, an der das zu ersetzende Byte steht, eingesetzt werden soll (Bei "Jmp", "Bez", "Bnez" und "Jal" der Fall".

### Beispiel
```
Symbole:
.ZeigeR1AufLEDs:?
.FibonacciKonstante:?
.DiesIstNull:0
.Zahlen:100
.__VASM:0
.__MSDOSFS:0

Abschnitte:
MeinAbschnitt:
	Symbole:
	.IndexIstUngerade:24
	.FibonacciLoop:18
	.Programmende:27

	Relokationen:
	<28,16,16,65535,0,FibonacciKonstante,false>
	<29,16,16,65535,0,ZeigeR1AufLEDs,true>
	<31,6,26,67108863,0,ZeigeR1AufLEDs,true>

	Daten:
	00200000004000000060000000800000A0A40064F805001B808400018040000180600001E8640000A0A40064F405001B808400018020000180600001E8640000A0A40064F405001B8084000100620800E864000094A30002F80500180020180000401800A0A40064F80500120021100080010000FFE0000043FFFFFF40000000
AndererAbschnitt:
	Symbole:
	.Endidus:1

	Relokationen:

	Daten:
	F4010000C0210036

```
# Linker
Der Linker verknüpft alle .out Dateien, die vom Assembler erstellt worden sind. Er löst die Symbole auf, die in anderen Dateien definiert wurden, als sie verwendet werden und hängt alle Abschnitte aneinander. Bei erfolgreichem Linken erzeugt der Linker am Ende eine program.bin, die den vollständigen Code enthält.

Der Linker ist Teil des Programmbauers. Der Programmbauer befindet sich in Programmbauer/Executables.
WARNUNG: Die Assembler Version des Programmbauers für LINUX ist noch veraltet, weswegen der Programmbauer effektiv noch nutzlos für LINUX ist

# Loader