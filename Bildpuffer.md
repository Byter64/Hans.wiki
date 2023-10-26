# Bildpuffer

| Name | Richtung | Ursprung/Ziel | Beschreibung |
| :-   | :-       | :-            | :-           |
| x[7:0] | Eingang | Prozessor| Das erste Quellregister der Instruktion |
| y[7:0] | Eingang | Prozessor| Das zweite Quellregister der Instruktion |
| color[7:0]    | Eingang | Prozessor| Die Daten, die in das Zielregister geschrieben werden sollen |
| write  | Eingang | Prozessor| Das Zielregister der Instruktion |
| x_data[7:0]      | Eingang | HDMI_Transmitter| Falls hoch, wird ZielDaten[31:0] in das Zielregister geschrieben |
| y_data[7:0]      | Eingang | HDMI_Transmitter| Falls hoch, wird ZielDaten[31:0] in das Zielregister geschrieben |
| Clock_Eingang              | Eingang | EXTERN | Der Taktgeber für den Prozessor |
| Clock_Ausgang              | Eingang | EXTERN | Der Taktgeber für den Prozessor |
| PixelData[7:0]  | Ausgang | HDMI_Transmitter | Die Daten des Registers QuellRegister1 |