Dieser Artikel beschreibt die Funktionsweise des Assemblers, des Linkers und des Loaders.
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
Hier sind zum einen alle Symbole gelistet, die in dieser Datei definiert worden sind und **keine** Labels sind. Zum anderen werden alle Symbole, deren Wert nicht in dieser Datei definiert wurde, mit einem "?" als Wert hier aufgelistet.

### Abschnitte 
Hier sind alle relevanten Daten für die einzelnen Abschnitte (teilweise "Sections" genannt). Eine .out Datei kann mehrere Abschnitte, jedoch muss sie immer mindestens einen, beinhalten.

#### Symbole
Als erstes sind auch hier wieder Symbole gelistet. In dieser Symbolliste werden nur Symbole gelistet, die Labels sind **und** in diesem Abschnitt definiert worden sind.

#### Relokationen
Eine Relokation meint hier das Einsetzen von Daten. Diese werden in der Ausgabe aufgeschrieben, wenn der Assembler diese nicht selbst ausführen konnte (z.B. weil das dafür nötige Symbol dem Assembler nicht bekannt ist). Der Linker muss später diese Daten ersetzen, da zur Linkzeit die Werte aller Symbole bekannt sein müssen. (Anmerkung: Dies ist bei uns nur möglich, weil wir wissen, an welcher Speicheradresse unser Programm geladen wird. Bei z.B. geläufigen Betriebssystemen wie Windows oder Linux, muss der Loader teilweise noch Daten ersetzen.)

Eine Relokation trägt folgende Daten:
1. Den Index des (32-Bit) Bytes im Datenstring (Byteoffset)
2. Den Bitoffset innerhelb des Bytes (nach Bigendian, ein Bitoffest von 0 bedeutet, dass das Ersetzen beim linkesten (=höchstwertigsten) Bit beginnt)
3. Die Anzahl der Bits, die ersetzt werden sollen
4. Eine Bitmaske, die zusätzlich angibt, welche Bits ersetzt werden sollen
5. Ein zum Symbolwert zu addierender Wert, falls z.B. "Symbol + 10" im Assemblycode geschrieben steht 
6. Der Name des Symbols
7. Ob die Differenz zwischen dem Symbolwert und der Addresse, an der das zu ersetzende Byte steht, eingesetzt werden soll (Bei "Jmp", "Bez", "Bnez" und "Jal" der Fall"
8. Welcher Labeltyp dieses Relokaton hat ("none", "@l", "@h" oder "@ha")

#### Daten
Hier stehen die Daten des Abschnitts als Hex-Code und zwar sowohl Daten als auch Befehlscode des Abschnitts gemischt.
(Jedoch sollten Daten nicht einfach im Programmfluss erstellt werden, da diese sonst als Befehle interpretiert werden.)
Dabei gilt, dass ein Befehl genau 8 Hex-Stellen lang ist.
Wenn der Abschnitt keine Relokationen hat, ist dieser Code theoretisch bereits ausführbereit, da er keine externen Abhängigkeiten hat.

### Beispiel .hasm
```
.section ErsterAbschnitt

.set InErstemAbschnittDefiniertesSymbol, 256

InErstemAbschnittDefiniertesLabel:
Addi R1, R0, InErstemAbschnittDefiniertesSymbol
Addi R2, R2, InZweitemAbschnittDefiniertesSymbol
cei R3, R1, UndefiniertesSymbol
bez R3, InErstemAbschnittDefiniertesLabel

Ende:
jmp Ende

.section ZweiterAbschnitt

.set InZweitemAbschnittDefiniertesSymbol 0x20 

;Ein Abschnitt darf auch weder Code noch Daten enthalten
```

### Beispiel .out
```
Symbole:
.UndefiniertesSymbol:?
.InZweitemAbschnittDefiniertesSymbol:32
.InErstemAbschnittDefiniertesSymbol:256
.__VASM:0
.__MSDOSFS:0

Abschnitte:
ErsterAbschnitt:
	Symbole:
	.Ende:4
	.InErstemAbschnittDefiniertesLabel:0

	Relokationen:
	<2,16,16,0,0,UndefiniertesSymbol,false,none>

	Daten:
	8020010080420020A0610000F403FFFC43FFFFFF
ZweiterAbschnitt:
	Symbole:

	Relokationen:

	Daten:
	
```

# Linker
Der Linker verknüpft alle .out Dateien, die vom Assembler erstellt worden sind. Er löst die Symbole auf, die in einer Datei verwendet werden, aber in einer anderen Datei definiert worden sind. Außerdem löst er alle Relokationen auf, und hängt die Daten (nach Auflösung der Relokationen) aller Abschnitte hintereinander. Der Abschnitt mit dem Namen "Start" wird dabei immer an erste Stelle gestellt. Bei allen anderen Abschnitten ist die Reihenfolge willkürlich. Bei erfolgreichem Linken erzeugt der Linker am Ende eine program.bin, die den vollständigen Code enthält. Zusätzlich dazu schreibt der Linker an den Anfang der Ausgabe die Größe der beim Linken erstellten Datei (Hier schlechte Aufgabenteilung. Das sollte nicht vom Linker übernommen werden). Optional kann statt einer .bin auch eine .txt Datei ausgegeben, in der dieselben Daten allerdings in Hex codiert stehen.

Der Linker ist Teil des Programmbauers. Der Programmbauer befindet sich in Programmbauer/Executables.
WARNUNG: Die Assembler Version des Programmbauers für LINUX ist veraltet, weswegen der Programmbauer nutzlos für LINUX ist

# Loader
Der Loader besteht aus zwei Teilen. Zum einen muss das vom Programmbauer erzeugte Programm auf eine SD-Karte geladen werden. Zum anderen muss der Hans diese Daten von der SD-Karte in seinen RAM laden.

## Programm auf die SD-Karte laden
Hierfür gibt es (bis jetzt) keine Automatisierung. Wir verwenden dafür das Programm [HxD](https://mh-nexus.de/de/hxd/), welches es ermöglicht ohne DateiSystem auf eine SD-Karte zu schreiben. Die Daten müssen auf den physischen Datenträger direkt an Adresse 0 (aus der .txt Ausgabe des Programmbauers) kopiert werden.

## Programm auf den Hans Laden
Dafür liest der Hans mithilfe eines SD-Kartenlesermoduls zuerst das erste Byte aus, in dem die Programmgröße steht. Anschließend, werden soviele Bytes in den RAM kopiert, wie das Programm groß ist. Das erste Datenbyte wird dabei an Adresse 0 des RAMs abgelegt und ist damit auch der erste Befehl, den der Prozessor anschließend ausführt.