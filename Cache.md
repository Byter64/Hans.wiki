Der Cache ist eine Komponente, die in üblichen Computern auf dem Prozessor liegt. Der Cache ist normalerweise in 3 Level unterteilt: L1, L2 und L3. Der Cache in diesem Projekt spiegelt den typischen L1-Cache wider. Der Cache ist dafür da, Zugriffszeiten des Prozessors auf den RAM zu verringern. Dafür werden Daten systematisch zwischengespeichert.

# Allgemein

| Name | Richtung | Ursprung/Ziel | Beschreibung |
| :- | :- | :- | :- |
| ProzessorSchreiben        | Eingang | Prozessor | Hoch, wenn geschrieben werden soll |
| ProzessorLesen            | Eingang | Prozessor | Hoch, wenn gelesen werden soll |
| ProzessorAdresse          | Eingang | Prozessor | Die Adresse, die gelesen oder beschrieben werden soll |
| ProzessorSchreibDaten     | Eingang | Prozessor | Die Daten, die geschrieben werden sollen |
| RAMLesDaten               | Eingang | RAM       | Die Daten, die der RAM wieder gibt |
| RAMDatenGeschrieben       | Eingang | RAM       | Hoch, wenn der RAM geschrieben hat |
| RAMDatenGelesen           | Eingang | RAM       | Hoch, wenn der RAM gelesen hat |
| Clock                     | Eingang | EXTERN    | Der Taktgeber |
| Reset                     | Eingang | EXTERN    | Das Reset-Signal |
| ProzessorLesDaten         | Ausgang | Prozessor | Die Daten, die gelesen wurden |
| ProzessorDatenGeschrieben | Ausgang | Prozessor | Hoch, wenn geschrieben wurde |
| ProzessorDatenGelesen     | Ausgang | Prozessor | Hoch, wenn gelesen wurde |
| RAMSchreiben              | Ausgang | RAM       | Hoch, wenn der RAM schreiben soll |
| RAMLesen                  | Ausgang | RAM       | Hoch, wenn der RAM lesen soll |
| RAMAdresse                | Ausgang | RAM       | Die Adresse, die vom RAM gelesen oder beschrieben werden soll |
| RAMSchreibDaten           | Ausgang | RAM       | Die Daten, die der RAM schreiben soll |

# Funktionsweise

L1-Cache ist typischerweise direkt abgebildet, das heißt dass jedes Set genau einen Block hat. Es gibt zwei Parameter die angepasst werden können:
| Parameter | Beschreibung |
| :- | :- |
| CACHESIZEBITS | Gibt an, dass 2<sup>CACHSIZEBITS</sup> Bytes im Cache gespeichert werden können. Bei CACHESIZEBITS = 4 können 2<sup>4</sup> = 16 Bytes im Cache gespeichert werden. |
| BLOCKSIZEBITS | Gibt an, dass 2<sup>BLOCKSIZEBITS</sup> Bytes in einem Block gespeichert werden. Bei BLOCKSIZEBITS = 2 werden 2<sup>2</sup> = 4 Bytes in einem Block gespeichert. |

## Block

Der Speicher des Caches ist in Blöcke aufgeteilt. Ein Block besteht aus einer bestimmten Anzahl an Bytes. Jeder Block hat META-Daten zum Speicher:
| Datenname | Beschreibung |
| :- | :- |
| Valid    | Gibt an, ob im Block brauchbare Daten gespeichert sind. |
| Modified | Gibt an, ob die Daten im Block verändert wurden. |
| Tag      | Gibt den assoziierten Tag der gespeicherten Daten an, damit auf die Adresse im RAM rüchgeschlossen werden kann. |

## Adresse

Der Cache erhält eine RAM-Adresse vom Prozessor von der gelesen oder auf die geschrieben werden soll. Diese Adresse wird in drei Komponenten aufgeteilt:
| Komponente | Position | Länge | Beschreibung |
| :- | :- | :- | :- |
| Tag    | 1 | Adresslänge - CACHESIZEBITS   | Der Tag bestimmt die Assoziation des Blocks im Cache zum Block im RAM. |
| Index  | 2 | CACHESIZEBITS - BLOCKSIZEBITS | Der Index bestimmt den Block im Cache. |
| Offset | 3 | BLOCKSIZEBITS                 | Der Offset bestimmt die Stelle im Block. |

## Zustände

![](https://github.com/Byter64/Hans/blob/main/Artefakte/Cache.png?raw=true)

### IDLE

Der Cache erhält eine Adresse von der gelesen oder auf die geschrieben werden soll. Durch die Adresse wird der dazugehörige Block im Cache gefunden. Abhängig von den META-Daten des Blocks wechselt der Cache in einen anderen Zustand:
| Bedingung | Folgezustand | Beschreibung |
| :- | :- | :- |
| Block ist nicht valid                                                 | READ   | In dem Block sind keine brauchbaren Daten vorhanden. Der Block der Adresse kann aus dem RAM gelesen werden. |
| Tag der Adresse ist nicht Tag des Blocks und Block ist modified       | WRITE  | In dem Block sind veränderte Daten gespeichert. Sie müssen erst noch in den RAM geschrieben werden. |
| Tag der Adresse ist nicht Tag des Blocks und Block ist nicht modified | READ   | In dem Block sind Daten vorhanden die überschrieben werden können |
| Ansonsten                                                             | RETURN | Die Daten im Block können ausgegeben oder verändert werden. |

### WRITE_START

Dieser Zustand ist nur dazu da, damit der RAM Ausgang zum Schreiben einen Takt Pause hat um einen Auftakt zu generieren.
Folgezustand: WRITE

### WRITE

Der Cache schreibt die gespeicherten Daten in einem Cache-Block in den dazugehörigen RAM-Block. Da mehrere Bytes geschrieben werden müssen gibt es mehrere Durchläufe die durch die Variable _current_ram_offset_ und _next_ram_offset_ geregelt werden. Sobald ein Byte in den RAM-Block geschrieben wurde, wechselt der Cache in den nächsten Zustand:
| Bedingung | Folgezustand | Beschreibung |
| :- | :- | :- |
| _next_ram_offset_ ist 0       | READ        | Der Block wurde fertig geschrieben. Ein neuer Block kann jetzt eingelesen werden. |
| _next_ram_offset_ ist nicht 0 | WRITE_START | Der Block wurde noch nicht fertig geschrieben. |

### READ_START

Dieser Zustand ist nur dazu da, damit der RAM Ausgang zum Lesen einen Takt Pause hat um einen Auftakt zu generieren.
Folgezustand: READ

### READ

Der Cache liest die Daten des RAM-Blocks gegeben durch die Adresse in den dazugehörigen Cache-Block. Da mehrere Bytes gelesen werden müssen gibt es mehrere Durchläufe die durch die Variable _current_ram_offset_ und _next_ram_offset_ geregelt werden. Sobald ein Byte aus den RAM-Block gelesen wurde, wechselt der Cache in den nächsten Zustand:
| Bedingung | Folgezustand | Beschreibung |
| :- | :- | :- |
| _next_ram_offset_ ist 0       | RETURN     | Der Block wurde fertig gelesen. Die Daten im Block können ausgegeben oder verändert werden. |
| _next_ram_offset_ ist nicht 0 | READ_START | Der Block wurde noch nicht fertig gelesen. |

### RETURN

Falls Daten geschrieben werden sollen schreibt der Cache diese an die Adresse im Cache. Die Daten in der Adresse werden ausgegeben und im Zustand RETURN wird ProzessorDatenGelesen bzw. ProzessorDatenGeschrieben ausgegeben. Der Zustand wechselt direkt nach einem Takt wieder, aber die Daten bleiben weiter erhalten solange sich nicht die Adresse ändert.
Folgezustand: IDLE