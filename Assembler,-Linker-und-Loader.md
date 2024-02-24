Dieser Artikel beschreibt die Funktionsweise des Assemblers, des Linkers und des Loaders.
Für die Programmiersprache siehe [Assemblysprache](https://github.com/Byter64/Hans/wiki/Assemblysprache).

# Assembler
Der Assembler nimmt eine Textdatei und gibt eine Objektdatei-ähnliches Format aus, welches vom Linker weiterverarbeitet wird. 

Er ist mithilfe von Frank Willes [vasm](http://sun.hasenbraten.de/vasm/) geschrieben. Wir haben hier nur den Code für den prozessorspezifischen Teil und das Ausgabeformat geschrieben.

## Nutzung über die Konsole
Der Assembler befindet sich im "Assembler" Ordner. Er wird über die Kommandozeile mit folgendem Befehl ausgeführt:
```vasm Eingabe.Endung -Fhans -o Ausgabe.out ```
Wobei Eingabe.Endung die Textdatei samt Endung ist, die assembliert werden soll, und Ausgabe.out der Name der Ausgabedatei ist. "-o Ausgabe.out" kann auch weggelassen werden. Hierbei wird der Ausgabename automatisch zu "a.out" gesetzt.

## Ausgabeformat des Assemblers

Das Ausgabeformat des Linkers hat folgenden Aufbau:
1. Symbole: Unter diesem Punkt werden alle Konstanten zusammengefasst, also alle Symbole, die **keine** Labels darstellen. Falls der Wert eines verwendeten Symbols nicht in dieser Datei definiert wurde, wird der Wert mit einem Fragezeichen angegeben.
2. Abschnitte: Unter diesem Punkt werden alle in der Datei definierten Abschnitte aufgelistet. Jeder Abschnitt besteht aus drei Teilen: **Symbole** beinhaltet **alle** Symbole, die Labels darstellen und innerhalb dieses Abschnitts definiert sind. **Relokationen** beinhaltet alle Verwendungen von Symbolen, die nicht in dieser Datei definiert sind (siehe weiter unten [Relokationen](https://github.com/Byter64/Hans/wiki/Assembler,-Linker-und-Loader#Relokationen)). **Daten** beinhaltet den Programmcode dieses Abschnitts als Hexformat. Hierbei ist zu beachten, dass dieser Programmcode noch nicht funktionsfähig ist, falls noch Relokationen vorgenommen werden müssen.

### Relokationen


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

# Loader