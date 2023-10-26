# Bildpuffer

| Name | Richtung | Ursprung/Ziel | Beschreibung |
| :-   | :-       | :-            | :-           |
| X[7:0] | Eingang | Prozessor| Die X Position, die beschrieben werden soll |
| Y[7:0] | Eingang | Prozessor| Die Y Position, die beschrieben werden soll |
| Color[7:0]    | Eingang | Prozessor| Die Farbe, die beschrieben werden soll |
| Write  | Eingang | Prozessor| Falls hoch, wird Color in die oben genannte Addresse geschrieben |
| X_data[7:0]      | Eingang | HDMI_Transmitter| Die X Position, welche gelesen werden soll |
| Y_data[7:0]      | Eingang | HDMI_Transmitter| Die Y Position, welche gelesen werden soll |
| PixelData[7:0]  | Ausgang | HDMI_Transmitter | Die Farbe, die an der oben genannten Addresse gespeichert ist|
| Clock_Eingang              | Eingang | EXTERN | Der Taktgeber für den Prozessor |
| Clock_Ausgang              | Eingang | EXTERN | Der Taktgeber um mit dem Bildschirm zu kommunizieren |

Der Bildpuffer hat die Aufgabe ein Bild mit den Maßen 160x120 mit 8 Bit Farbtiefe zu speichern und die Daten dem HDMI Transmitter bereitzustellen.

Die 8 Bit sind aufgeteilt in RGB, wobei die Bits [7:5] den roten, [4:2] den grün, [1:0] den blauen Wert speichern. 

Die Ausgabe der PixelData[7:0] passiert asynchron, weshalb Clock_Ausgang zurzeit nicht benutzt wird.

Das Schreiben einer Farbe in den Bildpuffer passiert synchron mit Clock_Eingang.

Dafür muss die Addresse innerhalb der Dimension des Bildes und das Schreibsignal gesetzt sein.