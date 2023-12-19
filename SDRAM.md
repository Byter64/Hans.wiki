# RAM-Steuerung

| Name | Richtung | Ursprung/Ziel | Beschreibung |
| :-   | :-       | :-            | :-           |
| BefehlsCacheAdresse [AdressWeite-1:0] | Eingang | BefehlsCache    | Die Adresse die gelesen oder beschrieben werden soll |
| DatenCacheAdresse [AdressWeite-1:0]   | Eingang | DatenCache      | Die Adresse die gelesen oder beschrieben werden soll |
| VideoCacheAdresse [AdressWeite-1:0]   | Eingang | VideoCache      | Die Adresse die gelesen oder beschrieben werden soll |
| BefehlsCacheDaten [31:0]              | Eingang | BefehlsCache    | Die Daten die gelesen oder beschrieben werden soll |
| DatenCacheDaten [31:0]                | Eingang | DatenCache      | Die Daten die gelesen oder beschrieben werden soll |
| VideoCacheDaten [31:0]                | Eingang | VideoCache      | Die Daten die gelesen oder beschrieben werden soll |
| BefehlsCacheLesenSchreiben            | Eingang | BefehlsCache    | Hoch wenn gelesen, niedrig wenn beschrieben werden soll |
| DatenCacheLesenSchreiben              | Eingang | DatenCache      | Hoch wenn gelesen, niedrig wenn beschrieben werden soll |
| VideoCacheLesenSchreiben              | Eingang | VideoCache      | Hoch wenn gelesen, niedrig wenn beschrieben werden soll |
| BefehlsCacheAktion                    | Eingang | BefehlsCache    | Hoch wenn gelesen oder beschrieben werden soll |
| DatenCacheAktion                      | Eingang | DatenCache      | Hoch wenn gelesen oder beschrieben werden soll |
| VideoCacheAktion                      | Eingang | VideoCache      | Hoch wenn gelesen oder beschrieben werden soll |
| BefehlsCacheGeladen                   | Ausgang | BefehlsCache    | Hoch für einen Takt, wenn Daten fertig geschrieben oder gelesen wurden |
| DatenCacheGeladen                     | Ausgang | DatenCache      | Hoch für einen Takt, wenn Daten fertig geschrieben oder gelesen wurden |
| VideoCacheGeladen                     | Ausgang | VideoCache      | Hoch für einen Takt, wenn Daten fertig geschrieben oder gelesen wurden |
| DatenAusgabeCache [31:0]              | Ausgang | Alle Caches     | Die Daten die gelesen werden sollen liegen hier an |
| Eingabe an SDRAMController            | Eingabe | SDRAMController | TODO |
| Ausgabe an SDRAMController            | Ausgabe | SDRAMController | TODO |
| Clock | Eingang | EXTERN | Der Taktgeber |
| Reset | Eingang | EXTERN | Reset Signal (Nutzen bis jetzt noch fragwürdig) |

Die RAM-Steuerung verbindet Daten-, Instruktions (Befehls)- und Videocache mit dem auf dem ULX3s eingebauten SDRAM (IS42S16160G-7TL).
