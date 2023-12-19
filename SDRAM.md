# RAM-Steuerung

| Name | Richtung | Ursprung/Ziel | Beschreibung |
| :-   | :-       | :-            | :-           |
| BefehlsCacheAdresse [AdressWeite-1:0] | Eingang | BefehlsCache    | Die Adresse die gelesen oder beschrieben werden soll |
| DatenCacheAdresse [AdressWeite-1:0]   | Eingang | DatenCache      | Die Adresse die gelesen oder beschrieben werden soll |
| VideoCacheAdresse [AdressWeite-1:0]   | Eingang | VideoCache      | Die Adresse die gelesen oder beschrieben werden soll |
| BefehlsCacheDaten [31:0]              | Eingang | BefehlsCache    | Die Daten die gelesen oder beschrieben werden soll |
| DatenCacheDaten [31:0]                | Eingang | DatenCache      | Die Daten die gelesen oder beschrieben werden soll |
| VideoCacheDaten [31:0]                | Eingang | VideoCache      | Die Daten die gelesen oder beschrieben werden soll |
| BefehlsCacheLesen                     | Eingang | BefehlsCache    | Hoch wenn gelesen werden soll |
| DatenCacheLesen                       | Eingang | DatenCache      | Hoch wenn gelesen werden soll |
| VideoCacheLesen                       | Eingang | VideoCache      | Hoch wenn gelesen werden soll |
| BefehlsCacheSchreiben                 | Eingang | BefehlsCache    | Hoch wenn beschrieben werden soll |
| DatenCacheSchreiben                   | Eingang | DatenCache      | Hoch wenn beschrieben werden soll |
| VideoCacheSchreiben                   | Eingang | VideoCache      | Hoch wenn beschrieben werden soll |
| BefehlsCacheFertig                    | Ausgang | BefehlsCache    | Hoch für einen Takt, wenn Daten fertig geschrieben oder gelesen wurden |
| DatenCacheFertig                      | Ausgang | DatenCache      | Hoch für einen Takt, wenn Daten fertig geschrieben oder gelesen wurden |
| VideoCacheFertig                      | Ausgang | VideoCache      | Hoch für einen Takt, wenn Daten fertig geschrieben oder gelesen wurden |
| DatenAusgabeCache [31:0]              | Ausgang | Alle Caches     | Die Daten die gelesen werden sollen liegen hier an |
| Eingabe an SDRAMController            | Eingabe | SDRAMController | TODO |
| Ausgabe an SDRAMController            | Ausgabe | SDRAMController | TODO |
| Clock | Eingang | EXTERN | Der Taktgeber |
| Reset | Eingang | EXTERN | Reset Signal (Nutzen bis jetzt noch fragwürdig) |

Die RAM-Steuerung verbindet Daten-, Instruktions (Befehls)- und Videocache mit dem auf dem ULX3s eingebauten SDRAM (IS42S16160G-7TL).
