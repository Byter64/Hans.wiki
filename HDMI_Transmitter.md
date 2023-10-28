# HDMI_Transmitter

| Name | Richtung | Ursprung/Ziel | Beschreibung |
| :-   | :-       | :-            | :-           |
| X[7:0] | Ausgang | Bildpuffer | Die X Position des Pixels |
| Y[7:0] | Ausgang | Bildpuffer | Die Y Position des Pixels |
| PixelData[7:0]  | Eingang | Bildpuffer | Die Farbe, die an der oben genannten Addresse gespeichert ist|
| GPDI_DP    | Ausgang | GPDI_Ausgang | Ausgang der Farbe, codiert in DVI |
| Pclk              | Eingang | EXTERN | Der Taktgeber, 25 Mhz |

Modul wurde übernommen und angepasst von: https://github.com/BrunoLevy/learn-fpga/blob/master/FemtoRV/TUTORIALS/HDMI.md

Der HDMI_Transmitter hat die Aufgabe die Pixel eines Bildes an den Monitor codiert zu übertragen.

Durch die 8-Bit Farbtiefe im Bildpuffer müssen die Werte für den HDMI_Transmitter auf 24-Bit angepasst werden.

R wird somit zu {Pixeldata[7:5],00000}, G zu {Pixeldata[4:2],00000} und B zu {Pixeldata[1:0],000000} aufgeblasen.

