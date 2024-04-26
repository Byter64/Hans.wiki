# Allgemein
Die **H**albleiter**a**nsammlung für **n**icht so große **S**piele (kurz Hans) ist der Prozessor des Systems. 

Die Begriffe Instruktion und Befehl werden überall gleichbedeutend benutzt.
Ein Takt ist ein hoch und runter des Taktgebers.
Ein Zyklus ist die vollständige Ausführung eines Befehls.

# Aufbau
Hans besteht aus fünf Hauptmodule und ein paar Hilfsmodule. Der Befehlssatz ist der MIPS nachempfunden, allerdings stark vereinfacht (*und verschlechtert* <--noch entfernen). In den Modulen steht "EXTERN" dafür, dass das Ziel bzw. der Urpsrung dieses Signals ein Modul außerhalb des Prozessors ist.

![](https://github.com/Byter64/Hans/blob/main/Artefakte/Prozessordiagramm.png?raw=true)

## Instruktionsdekodierer
| Name | Richtung | Ursprung/Ziel | Beschreibung |
| :-   | :-       | :-            | :-           |
| Instruktion[31:0] | Eingang | EXTERN | Der nächste Befehl, der dekodiert werden soll|
| DekodierSignal | Eingang | Steuerung | Falls hoch, wird Instruktion[31:0] nun dekodiert |
| Clock | Eingang | EXTERN | Der Taktgeber für den Prozessor |
| Reset | Eingang | EXTERN | Das Resetsignal für den Prozessor |
| QuellRegister1[5:0] | Ausgang | Register | Das erste Quellregister der Instruktion |
| QuellRegister2[5:0] | Ausgang | Register | Das zweite Quellregister der Instruktion |
| ZielRegister[5:0] | Ausgang | Register | Das Zielregister der Instruktion |
| IDaten[31:0] | Ausgang | MultiplexerAluDaten | Der Immediateoperand der Instruktion |
| ImmediateAktiv | Ausgang| MultiplexerAluDaten | Falls hoch, hat die Instruktion einen 26- oder 16-Bit Immediateoperand |
| FunktionsCode[5:0] | Ausgang | ALU | Der Funktinscode für die Alu |
| JALBefehl | Ausgang | MultiplexerZielDaten, <br> Steuerung  | Falls hoch, ist der Befehl ein JAL |
| RelativerSprung | Ausgang | MultiplexerZielDaten| Falls hoch, ist der Befehl ein Sprungbefehl, der relativ zum PC springt |
| LoadBefehl | Ausgang | MultiplexerZielDaten, <br> Steuerung | Falls hoch, ist der Befehl ein Load(S) |
| StoreBefehl | Ausgang | Steuerung | Falls hoch, ist der Befehl ein Store(S) |
| UnbedingterSprungBefehl | Ausgang | Steuerung | Falls hoch, ist der Befehl ein Sprungbefehl, der ohne Bedingung springt |
| BedingterSprungBefehl | Ausgang | Steuerung | Falls hoch, ist der Befehl ein Sprungbefehl, der bei erfüllter Bedingung springt |
| AbsoluterSprung | Ausgang | MultiplexerAluDaten2 | Falls hoch, ist der Befehl ein Sprungbefehl, der den PC setzt |
| Sprungbedingung | Ausgang | Bedingungsprüfer | Falls hoch, ist der Befehl ein Bez |

Der Instruktionsdekodierer dekodiert den ihm gegebenen Befehl. Das bedeutet, dass er für die restlichen Module alle relevanten Informationen möglichst direkt zur Verfügung stellt. Daraus ergeben sich ein paar Besonderheiten:
1. Bei relativen Sprungbefehlen muss der Instruktionsdekodierer an die Alu den Funktionscode für eine Intaddition geben, weil hier die Alu den aktuellen PC mit dem Immediateoperand addieren muss.
2. Bei Storebefehlen muss der Instruktionsdekodierer die Bits im Befehl für das Zielregister statt an Zielregister an Quellregister2 weitergeben. Denn der Storebefehl braucht eigentlich zwei Quellregister. Eins, das die Adresse, an die gespeichert wird anzugeben (Quellregister1), und eins, um die Daten, die gespeichert werden sollen, anzugeben (Quellregister2).
3. Beim Addis-Befehl spiegelt der Opcode ((1)10000) nicht den Funktionscode (Addieren: (0)00000) wider. Hier muss der Instruktionsdekodierer, den Funktionscode fürs addieren explizit setzen.

## Register
| Name | Richtung | Ursprung/Ziel | Beschreibung |
| :-   | :-       | :-            | :-           |
| QuellRegister1[5:0]| Eingang | Instruktionsdekodierer | Das erste Quellregister der Instruktion |
| QuellRegister2[5:0]| Eingang | Instruktionsdekodierer | Das zweite Quellregister der Instruktion |
| ZielDaten[31:0]    | Eingang | MultiplexerZielDaten | Die Daten, die in das Zielregister geschrieben werden sollen |
| ZielRegister[5:0]  | Eingang | Instruktionsdekodierer | Das Zielregister der Instruktion |
| Schreibsignal      | Eingang | Steuerung| Falls hoch, wird ZielDaten[31:0] in das Zielregister geschrieben |
| Clock              | Eingang | EXTERN | Der Taktgeber für den Prozessor |
| Reset              | Eingang | EXTERN | Das Resetsignal für den Prozessor|
| QuellDaten1[31:0]  | Ausgang | MultiplexerNeuerPC, <br> Nullprüfer, <br> MultiplexerAluDaten2 | Die Daten des Registers QuellRegister1 |
| QuellDaten2[31:0]  | Ausgang | MultiplexerAluDaten, <br> EXTERN | Die Daten des Registers QuellRegister2 |

Die Register speichern Daten, um diese möglichst schnell Befehlsübergreifend verwenden zu können. Das Registermodul erlaubt zwei Quellregister anzugeben. Deren Inhalte liegen dann an den entsprechenden Ausgängen an. Außerdem kann ein Zielregister angegeben werden, wodurch die Daten dieses Registers überschrieben werden. Hans hat **zwei Registersätze mit jeweils 32 Registern**. Welcher Registersatz verwendet wird, entscheidet das höchstwertigste Bit in der Registeradresse.
1. Allgemeine Register. Hier werden grundsätzlich Int- und Logikoperationen und alle anderen Befehle, die nicht in den anderen Sätzen ausgeführt werden, ausgeführt. Das Register mit Index 0 ist hier ein Nullregister. D.h. sein Wert ist immer 0 und kann auch nicht überschrieben werden.
2. Gleitkommaregister. Hier werden alle Berechnungen mit Gleitkommaarithmetik ausgeführt.

## Steuerung
| Name | Richtung | Ursprung/Ziel | Beschreibung |
| :-   | :-       | :-            | :-           |
| BefehlGeladen			| Eingang | Steuerung| Falls hoch, ist der nächste Befehl bereit zum ausgeführt werden |
| LoadBefehl				| Eingang | Steuerung| Falls hoch, ist der aktuelle Befehl ein Load |
| StoreBefehl				| Eingang | Steuerung| Falls hoch, ist der aktuelle Befehl ein Store |
| JALBefehl				| Eingang | Steuerung| Falls hoch, ist der aktuelle Befehl ein JAL |
| UnbedingterSprungBefehl	| Eingang | Steuerung| Falls hoch, ist der aktuelle Befehl ein unbedingter Sprung |
| BedingterSprungBefehl	| Eingang | Steuerung| Falls hoch, ist der aktuelle Befehl ein bedingter Sprung |
| Bedingung				| Eingang | Bedingungsprüfer | Falls hoch, ist die Bedingung für bedingte Sprünge erfüllt |
| ALUFertig				| Eingang | Alu | Falls hoch, ist das Ergebnis von der ALU bereit |
| DatenGeladen				| Eingang | EXTERN | Falls hoch, sind externe Daten bereit |
| DatenGespeichert			| Eingang | EXTERN | Falls hoch, sind externe Daten gespeichert |
| Clock					| Eingang | EXTERN | Der Taktgeber des Prozessors |
| Reset					| Eingang | EXTERN | Das Resetsignal des Prozessors |
| LoadBefehlSignal			| Ausgang | EXTERN | Falls hoch, soll von extern der nächste Befehl geladen werden |
| DekodierSignal			| Ausgang | Instruktionsdekodierer | Falls hoch, soll der nächste Befehl dekodiert werden |
| ALUStartSignal			| Ausgang | Alu | Falls hoch, soll die Alu mit dem Rechnen beginnen <br> (Ist nur für einen Takt hoch) |
| RegisterSchreibSignal			| Ausgang | Register | Falls hoch, soll Zieldaten in das Zielregister geschrieben werden |
| LoadDatenSignal			| Ausgang | EXTERN | Falls hoch, soll von extern Daten geladen werden |
| StoreDatenSignal			| Ausgang | EXTERN | Falls hoch, soll nach extern Daten gespeichert werden |
| PCSignal				| Ausgang | Programmzähler | Falls hoch, soll der PC aktualisiert werden |
| PCSprungSignal			| Ausgang | Programmzähler| Falls hoch, soll der PC überschrieben werden |


Die Steuerung koordiniert die Module im Hans. Sie gibt zur passenden Zeit Startsignale an die anderen Module. Intern ist die Steuerung einem Automaten (DEA) nachempfunden. Folgendes Diagramm zeigt die Zustände der Steuerung. ![Bild des Automaten der Steuerung](https://github.com/Byter64/Hans/blob/main/Artefakte/Steuerung_Automat.png)

Zu beachten ist, dass der Zustand "Hilfszustand" nicht in der Steuerung existiert. Er existiert nur zur Übersichtlichkeit im Diagramm. Die Steuerung springt direkt von "ALU" zu einem der Writeback-Zustände, sobald ALUFertig hoch ist. Die Übergangssymbole entsprechen den Signalen, die hoch sein müssen, damit die Steuerung diesen Übergang vollzieht.

Eine Besonderheit hat die Steuerung: Bei einem JAL muss der erhöhte PC vor dem Writeback gespeichert werden, weil beim Writeback der PC überschrieben wird.

## ALU
| Name | Richtung | Ursprung/Ziel | Beschreibung |
| :-   | :-       | :-            | :-           |
| Daten1[31:0]       | Eingang | MultiplexerAluDaten2 | Der erste Operand |
| Daten2[31:0]       | Eingang | MultiplexerAluDaten| Der zweite Operand |
| FunktionsCode[5:0] | Eingang | Instruktionsdekodierer | Der Funktionscode. Bestimmt die Operation |
| StartSignal        | Eingang | Steuerung | Falls hoch, fängt die ALU an zu rechnen |
| Clock              | Eingang | EXTERN | Der Taktgeber des Prozessors |
| Reset              | Eingang | EXTERN | Das Resetsignal des Prozessors |
| HatFertigGerechnet | Ausgang | Steuerung | Falls hoch, ist die ALU fertig und das Ergebnis steht in Ergebnis[31:0] |
| Ergebnis[31:0]     | Ausgang | MultiplexerNeuerPC, <br> MultiplexerZielDaten, <br> EXTERN| Das Ergebnis der letzten ausgeführten Rechnung |

Die ALU ist das Herz vom Hans. Sie verrechnet die anliegenden Daten mit der anliegenden Operation. Bei manchen Operationen, z.B. Not, wird nur der erste Operand benötigt. Unterschiedliche Operationen brauchen unterschiedlich lange, bis sie fertig sind. Hier ist eine Übersicht: 

| Dauer <br> in Takten | Befehle |
| :-                   | :- |
| 1 | Add, Sub, Mul, Sla, Sra, Ce, Cne, Cg, Cl, Cgu, Clu, Not, And, Or, Xor, Xnor, Sll, Srl, Ce.s, Cne.s, FToUI |
| 2 | FToI |
| 5 | IToF, UIToF |
| 7 | Add.s, Sub.s, Cg.s, Cl.s |
| 9 | Mul.s |
| 10 | Sqrt.s (zurzeit nicht unterstützt) |
| 16 | Sqrt* |
| 32 | Mod*, Div* |
| 36 | Div.s |

*Maximale Anzahl an Takten

Quellen von nicht selber geschriebenen Modulen:
- Alle Float Module: [Verilog Math](https://github.com/dawsonjon/verilog-math)
- Int Division und Modulo: [Goldschmidt Integer Divider - Parallel](https://github.com/jg-fossh/Goldschmidt_Integer_Divider_Parallel)
- Int Quadratwurzel: [Synthesizable clocked square-root](https://verilogcodes.blogspot.com/2020/12/synthesizable-clocked-square-root.html)

## Programmzähler (PC)
| Name | Richtung | Ursprung/Ziel | Beschreibung |
| :-   | :-       | :-            | :-           |
| NeuerPC[25:0]     | Eingang | MultiplexerNeuerPC | Der neue PC, auf den der Programmzähler gesetzt werden soll|
| SchreibSignal     | Eingang | Steuerung | Falls hoch, wird der Programmzähler mit NeuerPC[25:0] überschrieben |
| TaktSignal        | Eingang | Steuerung | Falls hoch, wird der Programmzähler um eins erhöht|
| Reset             | Eingang | EXTERN | Das Resetsignal des Prozessors |
| AktuellerPC[25:0] | Ausgang | MultiplexerAluDaten2, <br> MultiplexerZielDaten, <br> EXTERN | Der aktuelle Wert des Programmzählers |

Der Programmzähler verwaltet den Zeiger auf den aktuellen Befehl. Der Programmzähler erhöht seinen PC nach jedem fertig ausgeführten Befehl um eins. Falls ein Sprungbefehl ausgeführt wird, wird der PC mit dem Ziel des Sprungs überschrieben und anschließend um eins erhöht. Dadurch ergibt der Befehl `jmp -1` eine Endlosschleife.

## Bedingungsprüfer
| Name | Richtung | Ursprung/Ziel | Beschreibung |
| :-   | :-       | :-            | :-           |
| Eingang[31:0] | Eingang | Register | Der Bitstring, der auf null geprüft werden soll |
| GleichNullPruefen | Eingang | Instruktionsdekodierer | Falls hoch, ist Ergebnis := Eingang[31:0] == 0, <br> ansonsten Ergebnis := Eingang[31:0] != 0 |
| Ergebnis | Ausgang | Steuerung | Das Ergebnis |

Das unnötigste Modul, dass wir haben. Ergebnis = (Eingang == 0)

## Multiplexer
Multiplexer entscheiden zwischen Signalen anhand von Steuerungssignalen. Wir haben in unserem Entwurf insgesamt 4 explizite Multiplexer.

### MultiplexerZielDaten
| Name | Richtung | Ursprung/Ziel | Beschreibung |
| :-   | :-       | :-            | :-           |
| ALUErgebnis[31:0]  | Eingang | ALU | Das Ergebnis der ALU |
| AktuellerPC[25:0]  | Eingang | Programmzähler | Der aktuelle PC |
| LoadErgebnis[31:0] | Eingang | EXTERN | Daten, die von extern geladen worden sind |
| JALBefehl          | Eingang | Instruktionsdekodierer | Falls hoch, ist der aktuelle Befehl ein JAL |
| LoadBefehl         | Eingang | Instruktionsdekodierer| Falls hoch, ist der aktuelle Befehl ein Load |
| ZielDaten[31:0]    | Ausgang | Register | Die Daten, die weitergegeben werden sollen: <br> Standard: ALUErgebnis <br> JALBefehl == 1: AktuellerPC <br> LoadBefehl == 1: LoadErgebnis |

### MultiplexerAluDaten
| Name | Richtung | Ursprung/Ziel | Beschreibung |
| :-   | :-       | :-            | :-           |
| RegisterDaten2[31:0]  | Eingang | Register | Daten aus Quellregister 2 |
| Immediate[31:0]  | Eingang | Instruktionsdekodierer | Der Immediate des Befehls |
| ImmediateAktiv | Eingang | Instruktionsdekodierer | Falls hoch, hat der aktuelle Befehl einen Immediate |
| Daten2[31:0]    | Ausgang | ALU | Die Daten, die weitergegeben werden sollen: <br> Standard: RegisterDaten2 <br> ImmediateAktiv == 1: RegisterDaten|

### MultiplexerAluDaten2
| Name | Richtung | Ursprung/Ziel | Beschreibung |
| :-   | :-       | :-            | :-           |
| AktuellerPC[25:0]  | Eingang| Programmzähler | Der aktuelle PC |
| QuellDaten1[31:0]  | Eingang| Register | Daten aus Quellregister 2 |
| RelativerSprungBefehl | Eingang| Instruktionsdekodierer | Falls hoch, ist der aktuelle Befehl ein relativer Sprung|
| Daten1[31:0]    | Ausgang | ALU | Die Daten, die weitergegeben werden sollen: <br> Standard: QuellDaten1 <br> RelativerSprungBefehl == 1: AktuellerPC|

### MultiplexerNeuerPC
| Name | Richtung | Ursprung/Ziel | Beschreibung |
| :-   | :-       | :-            | :-           |
| RelativerPC[31:0]  | Eingang | ALU | Der neue PC, falls es einen relativen Sprung gibt |
| AbsoluterPC[31:0]  | Eingang | Register | der neue PC, falls es einen absoluten Sprung gibt |
| IstAbsolut| Eingang | Instruktionsdekodierer | Falls hoch, ist der aktuelle Befehl ein absoluter Sprung|
| NeuerPC[25:0]    | Ausgang | Programmzähler | Die Daten, die weitergegeben werden sollen: <br> Standard: RelativerPC <br> IstAbsolut== 1: AbsoluterPC|