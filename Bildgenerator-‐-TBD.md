# Bildgenerator

## Bild

Das Programm nimmt eine Bild entgegen welches im [Bildgenerator](../blob/main/BildGenerator) ist und "picture.png" benannt ist.
Als Ausgabe gibt es eine picture.mem Datei, welche in verilog eingelesen werden kann.

## Programm

Das Java Programm findet man unter dem [BildzuBild](../blob/main/BildGenerator/BildzuBildBild) Ordner und kann einfach durch InteliJ verändert werden.
Das Programm nimmt ein Bild entgegen und wandelt es in 8-Bit Farbtiefe in ein Speicherformat um, sodass man Register leichter beschreiben kann.

## Speicher einlesen

Um Speicherzellen in Verilog zu beschreiben ist der readmemb("Datei", Register) Befehl benötigt. Damit kann aus einer mem (oder txt ,nicht getestet) Datei Register leicht beschreiben. In der 
[HDMIBildpufferTest.v](../blob/main/Hardwareentwurf/FPGATests/HDMIBildpufferTest.v) wird die [picture.mem](../blob/main/Hardwareentwurf/FPGATests/picture.mem) Datei im 
[FPGATests](../blob/main/Hardwareentwurf/FPGATests) Ordner eingelesen. So muss man wenn man die picture.mem Datei erstellt hat, sie in den FPGATests Ordner verschieben. 