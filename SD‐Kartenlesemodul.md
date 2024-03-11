Modul SDKarte

| Name            | Richtung | Ursprung/Ziel | Beschreibung |
| :-              | :-       | :-            | :-           |
| Clock           | Eingang  | EXTERN        | Taktgeber, 25Mhz |
| Reset           | Eingang  | EXTERN        | Resetsignal |
| <ins>Interface<ins>     |
| Adresse[31:0]   | Eingang  | CPU           | Welche Daten gelesen werden sollen [31:12] Sektoradresse, [11:6] Datenadresse, [5:0] ignoriert|
| Lesen           | Eingang  | CPU           | Hoch wenn gelesen werden soll |
| Daten[31:0]     | Ausgang  | CPU           | Daten die gelesen werden |
| Fertig          | Ausgang  | CPU           | Hoch wenn Daten gelesen werden können |
| Busy            | Ausgang  | CPU           | Hoch wenn Modul gerade beschäftigt ist |
| <ins>SDKarte<ins>     |
| MISO            | Eingang  | IO-Pins        | Master in Slave out |
| CS              | Ausgang  | IO-Pins        | Chip select |
| MOSI            | Ausgang  | IO-Pins        | Master out Slave in |
| SCLK            | Ausgang  | IO-Pins        | Clock für SDKarte |

Sd_controller Modul genommen von:
https://web.mit.edu/6.111/volume2/www/f2019/tools/sd_controller.v

Das Modul nimmt eine Adresse und liest (hoffentlich) 32-Bit von der Adresse aus. Dafür gibt er den Sektor an das SD_controller Modul weiter. Ein Sektor besteht aus 512 Bytes und ist somit 128 32-Bit Daten. Durch einen Zähler und der Datenadresse werden somit die richtigen 32-Bit gespeichert und weitergegeben.