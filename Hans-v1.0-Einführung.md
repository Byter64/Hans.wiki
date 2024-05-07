Hallo Welt! Du willst ein Spiel für den Hans entwickeln? Dann bist du hier genau richtig. Hier soll der Hans aus (Assembly-)Programmierersicht erklärt werden. An Vorkenntnissen sollte man zumindest wissen, was Assembly ist, und wenn man sein eigenes Spiel auch testen möchte, sollte man ein [ULX3S](https://radiona.org/ulx3s/) FPGA Board besitzen (erhältlich z.B. über Mouser).

# Ein Assemblyprogramm schreiben
Assemblersprache (kurz Assembler) ist eine einfache Programmiersprache. Die Grundregel, die diese Programmiersprache ausmacht ist: Ein Befehl in Assembly wird in genau einen Befehl für den Prozessor umgewandelt (nicht in zwei, nicht in drei, sondern genau einen). Dabei hat die Assemblysprache eines Prozessors meistens mehr Befehle als der Befehlssatz selbst, weil Assembly bereits einige Komfortfunktionen bietet.

Das Assemblyprogramm kann in mehrere Dateien aufgeteilt werden, jedoch müssen alle diese Dateien mit ".asm" enden, damit sie vom Programmbauer erfasst werden. außerdem müssen diese Dateien alle in einem Ordner liegen (Unterordner sind erlaubt). Eine Datei muss immer mindestens einen Abschnitt (.section _Abschnittname_) beinhalten. Jedes Programm sollte einen Abschnitt namens "Start" haben, da ein so benannter Abschnitt immer der Anfang des Programms sein wird. Wichtig noch anzumerken: das Register R0 ist ein Nullregister, sein Wert ist immer 0 und kann nicht überschrieben werden. Für mehr Informationen und eine Übersicht aller verfübaren Assemblybefehle siehe [Assemblysprache](https://github.com/Byter64/Hans/wiki/Assemblysprache).

## Beispielprogramm
Dieses Programm kartiert jeden Knopf auf eine LED des Boards. Wenn ein Knopf also gedrückt wird, leuchtet die ihm zugewiesene LED auf.
``` asm
.section Start

Addi R1, R0, 1   ;Setze R1 auf 1
Slli R1, R1, 29  ;Setze R1 auf Adresse für LEDs
Addi R2, R0, 1   ;Setze R2 auf 1
Slli R2, R2, 30  ;Setze R2 auf Adresse für Knöpfe

Schleife:
Load R3, R2, 0   ;Lade in R3 den Zustand der Knöpfe
Store R1, R3, 0  ;"Speichere" den Zustand der Knöpfe in den LEDs
jmp Schleife     ;Wiederhole das Programm
```
# LEDs, Knöpfe und Bild
Der Hans kann die auf dem Board befindlichen LEDs und Knöpfe, inklusive den Bildausgang, ansprechen. Dies ist über die normalen Store und Load Befehle möglich. Dabei müssen für die entsprechenden Objekte bestimmte Bits der Adresse auf eins sein. Ist eines dieser Bits gesetzt, wird nicht mehr mit dem RAM kommuniziert, sondern mit den entsprechenden Objekten.

| Bit | Funktion | Lesbar | Beschreibbar | Daten |
| - | - | - | - | - |
| 31 | Bildpuffer | Ja | Ja | Bits [7:0]: X Position<br>Bits [15:8]: Y Position |
| 30 | Knöpfe | Ja | Nein | Bit 0: An/Aus¹<br>Bit 1: F1<br>Bit 2: F2<br>Bit 3: Oben<br> Bit 4: Unten<br>Bit 5: Links<br>Bit 6: Rechts |
| 29 | LEDs | Nein | Ja | Bit 0: Rechteste LED<br>...<br>Bit 7: Linkeste LED |

Anmerkungen:
1. Der An/Aus Knopf ist low-aktiv. Das heißt, sein Wert ist standardmäßig auf 1 und wird zu 0 solange er gedrückt wird.

# Kennzahlen 
## Prozessor
* Taktrate: 20 MHz
* Minimale Takte pro Zyklus/Befehl: 5
* Register: 1 Nullregister, 31 allgemeine Register, 32 Floatregister

## Sonstiges
* Bildauflösung: 160 x 120
* Farbtiefe: 8 Bit, (3 Bit rot, 3 Bit grün, 2 Bit blau)
* LEDs: 8 Stück
* Knöpfe: 7 (hoch, runter, links, rechts, F1, F2, An/Aus)

Wichtige Infos:
1. Wie kann ich ein mein Programm assemblieren? (Hier auf die entsprechende Wikiseite verweisen)
1. Wie kann ich mein Programm auf den Hans laden?
1. Der SD-Kartenleser funktioniert nicht immer.
1. PARTYYYYYYYY
1. Bitte Doom für Hans porten. Bei Fragen bitte an uns wenden.