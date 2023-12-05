Der Cache ist eine Komponente, die in typischen Computern auf dem Prozessor liegt. Der Cache ist meist in 3 Level unterteilt: L1, L2 und L3. Für dieses Projekt werden lediglich L1-Caches benutzt. Es gibt zwei 32 KiB Caches für den Prozessor und einen 256 KiB für die Grafikkarte. Der Cache ist dafür da Zugriffszeiten des Prozessors auf den RAM zu verringern. Dafür werden Daten systematisch zwischengespeichert.

# Funktionsweise

L1-Cache ist typischerweise direkt abgebildet, das heißt dass jedes Set genau einen Block hat. Für dieses Projekt bedeutet das, dass sich nicht mit der zusätzlichen Komplexität von Sets auseinander gesetzt werden muss. Es gibt zwei Parameter die angepasst werden können:
- CACHESIZEBITS: Gibt an, dass 2^CACHSIZEBITS Bytes im Cache gespeichert werden können. Bei CACHESIZEBITS = 4 können 2^4 = 16 Bytes im Cache gespeichert werden.
- BLOCKSIZEBITS: Gibt an, dass 2^BLOCKSIZEBITS Bytes in einem Block gespeichert werden. Bei BLOCKSIZEBITS = 2 werden 2^2 = 4 Bytes in einem Block gespeichert.

## Block

Der Speicher des Caches ist in Blöcke aufgeteilt. Ein Block besteht aus einer bestimmten Anzahl an Bytes. Jeder Block hat META-Daten zum Speicher:
- Valid: Gibt an, ob im Block brauchbare Daten gespeichert sind.
- Modified: Gibt an, ob die Daten im Block verändert wurden.
- Tag: Gibt den assoziierten Tag der gespeicherten Daten an, damit auf die Adresse im RAM rüchgeschlossen werden kann.

## Adresse

Der Cache erhält eine RAM-Adresse vom Prozessor von der gelesen oder auf die geschrieben werden soll. Diese Adresse wird in drei Komponenten aufgeteilt:
- Tag: Der Tag besteht aus dem Überschuss der Adresse, das heißt aus Adresslänge - CACHESIZEBITS. Er bestimmt die Assoziation eines Datenblocks im Cache mit dem dazugehörigen Datenblock im RAM.
- Index: Der Index besteht aus der Anzahl der Sets im Cache. Für den direkt abgebildeten Cache bedeutet das, dass er aus der Anzahl der Blöcke besteht, das heißt aus CACHESIZEBITS - BLOCKSIZEBITS. Er bestimmt das bzw. den Block dem die Adresse im Cache zugehörig ist.
- Offset: Der Offset besteht aus der Anzahl der Bytes in einem Block, das heißt aus BLOCKSIZEBITS. Er bestimmt die Zugehörigkeit der Adresse in einem Block.

## Zustände

Zunächst befindet sich der Cache im Zustand IDLE.

### IDLE

Der Cache erhält eine Adresse von der gelesen oder auf die geschrieben werden soll. Durch die Adresse wird der dazugehörige Block im Cache gefunden. Abhängig von den META-Daten des Blocks wechselt der Cache in einen anderen Zustand:
- Block ist nicht valid: In dem Block sind keine brauchbaren Daten vorhanden. Der Block der Adresse kann aus dem RAM gelesen werden. -> READ
- Tag der Adresse stimmt nicht mit Tag des Blocks überein:
  - Block ist modified: In dem Block sind veränderte Daten gespeichert. Sie müssen erst noch in den RAM geschrieben werden. -> WRITE
  - Block ist nicht modified: In dem Block sind Daten vorhanden die überschrieben werden können. -> READ
- Ansonsten: Die Daten im Block können ausgegeben oder verändert werden. -> RETURN

### WRITE_START

Dieser Zustand ist nur dazu da, damit der RAM Ausgang zum Schreiben einen Takt Pause hat um einen Auftakt zu generieren. -> WRITE

### WRITE

Der Cache schreibt die gespeicherten Daten in einem Cache-Block in den dazugehörigen RAM-Block. Da mehrere Bytes geschrieben werden müssen gibt es mehrere Durchläufe die durch die Variable _current_ram_offset_ und _next_ram_offset_ geregelt werden. Sobald ein Byte in den RAM-Block geschrieben wurden wechselt der Cache in den nächsten Zustand:
- _next_ram_offset_ ist 0: Der Block wurde fertig geschrieben. Ein neuer Block kann jetzt eingelesen werden. -> READ
- _next_ram_offset_ ist nicht 0: Der Block wurde noch nicht fertig geschrieben. -> WRITE_START

### READ_START

Dieser Zustand ist nur dazu da, damit der RAM Ausgang zum Lesen einen Takt Pause hat um einen Auftakt zu generieren. -> READ

### READ

Der Cache liest die Daten des RAM-Blocks gegeben durch die Adresse in den dazugehörigen Cache-Block. Da mehrere Bytes gelesen werden müssen gibt es mehrere Durchläufe die durch die Variable _current_ram_offset_ und _next_ram_offset_ geregelt werden. Sobald ein Byte aus den RAM-Block gelesen wurden wechselt der Cache in den nächsten Zustand:
- _next_ram_offset_ ist 0: Der Block wurde fertig gelesen. Die Daten im Block können ausgegeben oder verändert werden. -> RETURN
- _next_ram_offset_ ist nicht 0: Der Block wurde noch nicht fertig gelesen. -> READ_START

### RETURN

Falls Daten geschrieben werden sollen schreibt der Cache diese an die Adresse im Cache. Die Daten in der Adresse werden ausgegeben und im Zustand RETURN wird ProzessorDatenGelesen bzw. ProzessorDatenGeschrieben ausgegeben. Der Zustand wechselt direkt nach einem Takt wieder, aber die Daten bleiben weiter erhalten solange sich nicht die Adresse ändert. -> IDLE