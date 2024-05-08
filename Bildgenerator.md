# Bildgenerator

Der Bildgenerator ist ein Hilfsprogramm, um Bilder automatisch in das nötige Format für den Hans zu bringen. Es ist primär für Tests mit der Bildanzeige geschrieben worden. Die entstehenden .mem Dateien sind dafür gedacht, sie direkt im Verilog-Code einzubetten. Sie können potenziell auch von Software aus verwendet werden, jedoch wurde dies nie getestet.

Das Programm nimmt ein Bild entgegen, welches im Ordner "[Bildgenerator](../blob/main/BildGenerator)" ist und "picture.png" benannt ist.
Der Bildgenerator gibt eine Datei "picture.mem" aus, welche in Verilog eingelesen werden kann (siehe [Speicher einlesen](https://github.com/Byter64/Hans/wiki/Bildgenerator-%E2%80%90-TBD#speicher-einlesen)).

# Programm

Das Java Programm ist im Ordner "[BildzuBild](../blob/main/BildGenerator/BildzuBildBild)".

# Speicher einlesen

Um Speicherzellen in Verilog zu beschreiben wird der readmemb("Datei", Register) Befehl benötigt. Damit können aus einer ".mem"-Datei Register leichter beschrieben werden.
In der Datei "[HDMIBildpufferTest.v](../blob/main/Hardwareentwurf/FPGATests/HDMIBildpufferTest.v)" wird die "[picture.mem](../blob/main/Hardwareentwurf/FPGATests/picture.mem)" im Ordner "[FPGATests](../blob/main/Hardwareentwurf/FPGATests)" eingelesen. 

Die Ausgabedatei "picture.mem" muss darauf in den Ordner "FPGATests" verschoben werden. 