Modul SDKarte

| Name            | Richtung | Ursprung/Ziel | Beschreibung |
| :-              | :-       | :-            | :-           |
| <ins>Allgemein<ins>     |
| Clock           | Eingang  | EXTERN        | Taktgeber, sollten 25Mhz sein|
| Reset           | Eingang  | EXTERN        | Resetsignal |
| Adresse[31:0]   | Eingang  | CPU           | An welcher Adresse Daten gelesen werden sollen. Adresse ist für 32-Bit Bytes|
| Lesen           | Eingang  | CPU           | Hoch wenn gelesen werden soll |
| Daten[31:0]     | Ausgang  | CPU           | Daten die gelesen werden |
| Fertig          | Ausgang  | CPU           | Hoch wenn Daten bereit stehen |
| Busy            | Ausgang  | CPU           | Hoch wenn Modul gerade beschäftigt ist. Solange Busy hoch ist werden Leseanfragen ignoriert |
| <ins>SDKarte<ins>     |
| MISO            | Eingang  | IO-Pins        | Master in Slave out |
| CS              | Ausgang  | IO-Pins        | Chip select |
| MOSI            | Ausgang  | IO-Pins        | Master out Slave in |
| SCLK            | Ausgang  | IO-Pins        | Clock für SDKarte |

Sd_controller Modul genommen von:
https://web.mit.edu/6.111/volume2/www/f2019/tools/sd_controller.v

Das Modul nimmt eine Adresse (für 32-Bit Bytes) und liest 32-Bit von dieser Adresse aus. Das Modul ist nicht von Anfang an ansprechbar, weil sich der sd_controller erst initialisieren muss. Sobald [Busy] unten ist, ist das Modul bereit.

Beim Lesen mehrerer Daten direkt hintereinander sollte [Lesen] trotzdem nicht durchgängig hoch sein, sondern erst wieder hoch gesetzt werden, wenn [Busy] unten ist. Bei unseren Tests kam es sonst zu Fehlern.