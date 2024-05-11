Hallo Welt! Du willst ein Spiel für den Hans entwickeln? Dann bist du hier genau richtig. Hier soll der Hans aus (Assembly-)Programmierersicht erklärt werden. An Vorkenntnissen sollte man zumindest wissen, was Assembly ist, und wenn man sein eigenes Spiel auch testen möchte, sollte man ein [ULX3S](https://radiona.org/ulx3s/) FPGA Board besitzen (erhältlich z.B. über Mouser).

# Den Hans auf einen ULX3S spielen
Um den Hans auf einen ULX3S zu spielen, wird die [OSS-CAD-Suite](https://github.com/YosysHQ/oss-cad-suite-build) und die ulx3s.bit Datei aus Hans/Hardwareentwurf/FPGATests benötigt. Danach muss Folgendes gemacht werden:

1. Öffne "start.bat" aus der OSS-CAD-Suite
1. Navigiere in den Ordner FPGATests, wo sich die ulx3s.bit Datei befindet (cd *Dateipfad*)
1. Schließe den ULX3S mit einem Mikro-USB Kabel an deinen Rechner an. Das Kabel muss Daten übertragen können.
1. Lade die ulx3s.bit Datei auf den Flash-Speicher des FPGA-Boards (fujprog -j flash ulx3s.bit)

Wenn das Laden erfolgreich beendet worden ist, ist der Hans "installiert". Jedes mal, wenn der ULX3S mit dem Strom verbunden wird, startet der Hans nun automatisch, inklusive dem Programm auf der eingesteckten SD-Karte


# Ein Assemblyprogramm schreiben
Assemblersprache (kurz Assembly) ist eine einfache Programmiersprache. Die Grundregel, die diese Programmiersprache ausmacht ist: Ein Befehl in Assembly wird in genau einen Befehl für den Prozessor umgewandelt (nicht in zwei, nicht in drei, sondern genau einen). Dabei hat die Assemblysprache eines Prozessors meistens mehr Befehle als der Befehlssatz selbst, weil Assembly bereits einige Komfortfunktionen bietet.

Das Assemblyprogramm kann in mehrere Dateien aufgeteilt werden, jedoch müssen all diese Dateien mit ".hasm" enden, damit sie vom Programmbauer erfasst werden. außerdem müssen diese Dateien alle in einem Ordner liegen (Unterordner sind erlaubt). Eine Datei muss immer mindestens einen Abschnitt (.section _Abschnittname_) beinhalten. Ein Abschnitt ist ein Block, der Daten und Befehle beinhaltetet. Er dient zur Strukturierung des Programms. Jedes Programm sollte einen Abschnitt namens "Start" haben, da ein so benannter Abschnitt immer der Anfang des Programms sein wird. Wichtig noch anzumerken: das Register R0 ist ein Nullregister, sein Wert ist immer 0 und kann nicht überschrieben werden. Für mehr Informationen und eine Übersicht aller verfübaren Assemblybefehle siehe [Assemblysprache](https://github.com/Byter64/Hans/wiki/Assemblysprache).

Anmerkung: Es ist wichtig zu erwähnen, dass ein Abschnitt **nicht** einer Funktion entspricht. Das Konzept von Funktionen wie es in C, Java und co. existiert, gibt es in Assembly nicht. Jedoch können Funktionen mithilfe von Jal als "Funktionsaufruf" und Jreg als "Rücksprung zu direkt nach dem Funktionsaufruf" simuliert werden.
Konvention bei Abschnitten ist normalerweise einen "data" Abschnitt zu haben, der nur Daten enthält und einen Abschnitt "text", der nur Programmcode enthält. Wir wollen eine etwas andere (esoterischere) Aufteilung durch Abschnitte erzwingen. Nämlich dass ein Abschnitt in sich zusammengehörige Daten und Code bündelt, ähnlich einer Klasse bzw. Namespaces in Sprachen wie C, Java und co.

## Beispielprojekt
Um dich mit der Arbeitsweise vertraut zu machen, wird hier eine Schritt für Schritt Anleitung gegeben, wie man Projekte erstellt.
1. Erstelle einen Ordner an einem beliebigen Ort auf deinem Rechner. In diesem werden alle Dateien landen, die zu diesem Projekt gehören.
1. Erstelle in diesem Ordner eine Datei namens "Start.hasm". Achte dabei darauf, dass die Endung tatsächlich ".hasm" ist. Am besten aktivierst du "Dateinamenerweiterungen anzeigen".
1. Öffne die erstellte Datei mit dem Texteditor deiner Wahl. Wir empfehlen [Notepad++](https://notepad-plus-plus.org/downloads/), da wir für diesen Syntaxhervorhebungen geschrieben haben (zu finden im Ordner Programme\00_NotepadSyntaxHighlighter).

Jetzt wollen wir ein Programm erstellen, bei dem auf jede LED ein Knopf kartiert wird. Das heißt, dass zu jedem Knopf immer eine LED aufleuchtet, wenn man diesen drückt. Dazu muss der Zustand der Knöpfe zuerst abgefragt werden. Gedrückter Knopf == 1, ungedrückter Knopf == 0. Diese Zustände müssen dann an die LEDs geschickt werden. Auch hier gilt LED leuchtet == 1, LED leuchtet nicht == 0. Das ganze muss natürlich die ganze Zeit passieren, weswegen das Abfragen und schicken in einer Schleife ausgeführt werden muss.

1. Öffne die Datei "Start.hasm" (mit Notepad++)
1. Beginne einen Abschnitt namens "Start"
1. Speichere die "Knopfadresse" und die "LEDAdresse" (siehe unten den Abschnitt [LEDs, Knöpfe und Bild](https://github.com/Byter64/Hans/wiki/Hans-v1.0-Einf%C3%BChrung/#leds-kn%C3%B6pfe-und-bild))
1. Lade den Zustand der Knöpfe in ein freies Register
1. Speichere den Zustand der Knöpfe auf die LEDs
1. Setze die letzten beiden Schritte in eine Schleife

``` asm
.section Start   ;Beginne den Abschnitt "Start"

Addi R1, R0, 1   ;Setze R1 auf 1
Slli R1, R1, 29  ;Setze R1 auf Adresse für LEDs
Addi R2, R0, 1   ;Setze R2 auf 1
Slli R2, R2, 30  ;Setze R2 auf Adresse für Knöpfe

Schleife:
Load R3, R2, 0   ;Lade in R3 den Zustand der Knöpfe
Store R1, R3, 0  ;"Speichere" den Zustand der Knöpfe in den LEDs
jmp Schleife     ;Wiederhole das Programm
```
Wenn du das Programm soweit fertig hast, kannst du unter [Assemblieren und auf Hans laden](https://github.com/Byter64/Hans/wiki/Hans-v1.0-Einf%C3%BChrung/#assemblieren-und-auf-hans-laden) lesen, wie du dieses nun auf deinen ULX3S bekommst.


# LEDs, Knöpfe und Bild
Der Hans kann die auf dem Board befindlichen LEDs und Knöpfe (außer dem An/Aus Knopf), inklusive den Bildausgang, ansprechen. Dies ist durch memory-mapping mithilfe der normalen Store und Load Befehle möglich. Dabei müssen für die entsprechenden Objekte die oberen 8 Bit der Adresse einen bestimmten Wert haben. Ist solch ein Wert gegeben, wird mit dem entsprechenden Objekt kommuniziert anstatt mit dem RAM.

| Adresse[31:24] | Funktion | Lesbar | Beschreibbar | Daten |
| - | - | - | - | - |
| 0b00000001 | LEDs | Nein | Ja | Bit 7: Linkeste LED<br>...<br>Bit 0: Rechteste LED |
| 0b00000010 | LEDs | Nein | Ja | Bit 15: Linkeste LED<br>...<br>Bit 8: Rechteste LED |
| 0b00000011 | LEDs | Nein | Ja | Bit 23: Linkeste LED<br>...<br>Bit 16: Rechteste LED |
| 0b00000100 | LEDs | Nein | Ja | Bit 31: Linkeste LED<br>...<br>Bit 24: Rechteste LED |
| 0b00000101 | Bildpuffer 1¹ | Nein | Ja | Bit[7:5]: Rot<br> Bit[4:2]: Grün<br> Bit[1:0]: Blau |
| 0b00000110 | Bildpuffer 2¹ | Nein | Ja | Bit[7:5]: Rot<br> Bit[4:2]: Grün<br> Bit[1:0]: Blau |
| 0b00000111 | Bildpuffer wechseln | Nein | Ja | Egal |
| 0b00001000 | Knöpfe² | Ja | Nein | Bit 5: Rechts<br>Bit 4: Links<br>Bit 3: Unten<br>Bit 2: Oben<br>Bit 1: F2<br>Bit 0: F1<br> |


Anmerkungen:
1. Für die Bildpuffer werden die Positionen des Pixels wie folgt bestimmt: Adresse [15:8]: Y Position, Bits [7:0]: X Position.
2. Der An/Aus Knopf kann wie bereits erwähnt nicht abgefragt werden. 

Bildpuffer:
Es gibt zwei Bildpuffer. Dabei wird immer einer von beiden für den Bildausgang gelesen. Unabhängig davon, welcher gerade angezeigt wird, können beide angesprochen werden. Standardmäßig wird der erste Bildpuffer angezeigt. Der zweite Bildpuffer existiert, um screen tearing zu vermeiden. Um dies erfolgreich zu tun sollte folgende Schrittfolge eingehalten werden:
1. Bildpuffer 1 anzeigen
2. Auf Bildpuffer 2 das neue Bild schreiben
3. Bildpuffer tauschen (Bildpuffer 2 wird jetzt angezeigt)
4. Auf Bildpuffer 1 das neue Bild schreiben
5. Bildpuffer tauschen (Bildpuffer 1 wird jetzt angezeigt)
6. usw.

An/Aus Knopf:
Dieser Knopf kann gedrückt werden, um den ganzen Hans zurückzusetzen.

# Assemblieren und auf Hans laden

Für das Assemblieren steht der Programmbauer ([hier](https://github.com/Byter64/Hans/tree/main/Programmbauer/Executables/32-Bit)) zur Verfügung. In diesem wird der Ordner des Programms angegeben und der Zielordner, in den das fertige Programm gespeichert werden soll. Danach müssen die Knöpfe wie im Bild gezeigt gedrückt werden. Falls Fehler kommen, werden diese im Log ausgegeben. Weil wir den Prozess, das Programm auf die SD-Karte zu laden, noch nicht automatisiert haben, wird die Ausgabe als Hex Datei gebraucht. Für mehr Infos siehe [Assembler, Linker und Loader](https://github.com/Byter64/Hans/wiki/Assembler,-Linker-und-Loader).
![image](https://github.com/Byter64/Hans/assets/50293046/8d203cf0-3653-4dcb-a522-900d9e7cf4b0)

Wie bereits erwähnt, ist der Prozess, das Programm auf die SD-Karte zu laden, noch nicht automatisiert. Deswegen muss dies händisch erledigt werden. Dafür wird natürlich ein SD-Kartenleser gebraucht, oder anderweitige Geräte, um eine SD-Karte mit dem Rechner zu beschreiben. Hier ist wichtig, dass die SD-Karte ohne Dateisystem beschrieben wird, weil das Programm an Adresse 0 in der SD-Karte stehen muss. Mit einem Dateisystem kann das nicht gewährleistet werden. Für das Beschreiben der SD-Karte verwenden wir das Programm [HxD](https://mh-nexus.de/de/hxd/) und geben hier auch eine Anleitung für dieses Programm:

1. HxD mit Administratorrechten starten
2. Auf Extras -> Datenträger öffnen...
3. Den Haken bei "Schreibgeschützt öffnen" entfernen
4. Den SD-Karte unter "Physische Datenträger" auswählen
5. OK drücken, Warnung lesen und OK drücken
6. Das Programm aus der programm.txt kopieren
7. Oben Links in der Speicherübersicht von HxD (Bei Adresse 0) Rechtsklick -> Schreiben
8. Strg + S -> Ja, um die Änderungen auf die SD-Karte zu schreiben

In Bildern:
![image](https://github.com/Byter64/Hans/assets/50293046/98ec0948-1751-4a17-9a5a-b834c4873b9a)


Die fertig bespielte SD-Karte kann nun in den SD-Kartenslot des ULX3S gesteckt werden. Der ULX3S kann danach an den Strom angeschlossen werden. Falls das Programm nach ein paar Sekunden nicht startet, muss der ULX3S nochmal vom Strom genommen werden und wieder dran gehängt werden. Manchmal startet leider der SD-Kartenleser des Hans nicht korrekt, weswegen in solch einem Fall das ganze Board eben "neugestartet" werden muss.

# Kennzahlen 
## Prozessor
* Taktrate: 20 MHz
* Minimale Takte pro Zyklus/Befehl: 5
* Register: 1 Nullregister, 31 allgemeine Register, 32 Floatregister

## Sonstiges
* Bildauflösung: 160 x 120
* Farbtiefe: 8 Bit, (3 Bit rot, 3 Bit grün, 2 Bit blau)
* LEDs: 8 Stück
* Knöpfe: 6 Verwendbare (hoch, runter, links, rechts, F1, F2), 1 Resetknopf (An/Aus)