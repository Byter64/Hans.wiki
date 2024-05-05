Diese Seite beschreibt den Befehlssatz, vom Hans. Er beinhaltet alle Befehle, für die Hans eingebaute Logik hat. Für den Befehlssatz, der Assemblyprogrammen(/-ierern) zur Verfügung steht, siehe [Assemblysprache](https://github.com/Byter64/Hans/wiki/Assemblysprache).

# Aufbau
Hans ist ein RISC (reduced instruction set computer). Alle Befehle sind 32-Bit lang. Das höchstwertige Bit ist immer links und hat Index 31. Das niedrigstwertige Bit ist immer rechts und hat Index 0. Die Befehle sind in drei Kategorien unterteilt, die durch Bits 31:30 bestimmt sind. Beim Immediateformat wird Bit 30 zusätzlich als 5. Bit für den Funktionscode benutzt.

| Bits [31:30] | Format |
| :---:| :---: |
| 00 | Registerformat |
| 01 | Jumpformat |
| 1x | Immediateformat |

Der OP-Code für die ALU ( bzw. Funktionscode) besteht aus 6 Bits. Die obersten zwei bestimmen die Kategorie des OP-Codes, die unteren vier bestimmen die genaue Anweisung.


| Bits | - | 5:4 | 3:0 |
| :-:  | - | :-: | :-: |
| Zweck | - | Kategorie | Index |
| Größe| - | 2-Bits | 4-Bits |

| Bits [5:4] | Kategorie |
| :-: | :-: |
| 00 | Intarithmetik |
| 01 | Logik |
| 10 | Floatarithmetik |
| 11 | frei |



### **Registerformat** (R)
Befehle im R-Format haben zwei **Quellregister** (Q-Reg) und ein **Zielregister** (Z-Reg). Es gibt keinen Immediateoperanden. Der OP-Code für die ALU sind im "Block" **Funktion** gespeichert.

| Bits  | - | 31:30    | 29:26  | 25:21      | 20:16  | 15:11  | 10:6   | 5:0      |
| :---: | :-: | :----: | :----: | :--------: | :----: | :----: | :----: | :------: |
| Zweck | - | Format   | frei   | Z-Register | Q1-Reg | Q2-Reg | frei   | Funktion |
| Größe | - | 2-Bits   | 4-Bits | 5-Bits     | 5-Bits | 5-Bits | 5-Bits | 6-Bits   |

### **Immediateformat** (I)
Befehle im I-Format haben ein **Quellregister** und ein **Zielregister**. Zusätzlich hat es einen 16-Bit **Immediateoperanden**. Dieser ist grundsätzlich immer vorzeichenbehaftet, außer für logische Befehle (von andi bis slri). Es gibt hier nur 5 Funktionsbits, weil Bit 5 eh immer 0 ist, da keine Floats im Immediateoperand unterstützt werden.

| Bits  | - | 31:31    | 30:26    | 25:21      | 20:16  | 15:0   |
| :-:   | - | :------: | :----:   | :--------: | :----: | :----: |
| Zweck | - | Format   | Funktion | Z-Register | Q-Reg  | Immediate |
| Größe | - | 1-Bit    | 5-Bits   | 5-Bits     | 5-Bits | 16-Bits |

### **Jumpformat** (J)
Befehle im J-Format haben keine Register. Sie bestehen nur aus einem 26-Bit großen **Immediateoperanden**, der vorzeichenbehaftet ist.

| Bits  | - | 31:30    | 29:26   | 25:0      | 
| :---: | :-: | :----: | :----:  | :-------: |
| Zweck | - | Format   | OP-Code | Immediate |
| Größe | - | 2-Bits   | 4-Bits  | 26-Bits   |

# Befehlsübersicht
Kürzelerklärung:
* **Z** 	ist das Zielregister aus den allgemeinen Registern
* **Q1** 	ist der Inhalt des ersten Quellregisters aus den allgemeinen Registern
* **Q2** 	ist der Inhalt des zweiten Quellregisters aus den allgemeinen Registern
* **Zf** 	ist das Zielregister aus den Float-Registern
* **Qf1** 	ist der Inhalt des ersten Quellregisters aus den Float-Registern
* **Qf2** 	ist der Inhalt des zweiten Quellregisters aus den Float-Registern
* **PC**	ist der Programmzähler
* **IMO** 	ist der Immediate Wert. Dieser ist bei arithmetischen Befehlen immer vorzeichenbehaftet.
* **x**	markiert Bits, die Eingaben darstellen
* **z**	markiert Bits, die Ignoriert werden

| Kurzname | Typ | Bitcode | Kurzbeschreibung |
| :-| :-: | :- | :- |
| Add     | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 0000 | Z := Q1 + Q2 |
| Sub     | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 0001 | Z := Q1 - Q2 |
| Mul     | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 0010 | Z := Q1 · Q2 |
| Sqrt    | R | 000000 xxxxx xxxxx zzzzz zzzzz 00 0011 | Z := √Q1 |
| Div     | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 0100 | Z := Q1 : Q2 |
| Mod     | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 0101 | Z := Q1 mod Q2 |
| Sla     | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 0110 | Z := Q1 · 2^(Q2) |
| Sra     | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 0111 | Z := Q1 : 2^(Q2) |
| Ce      | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 1000 | Z := Q1 == Q2 |
| Cne     | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 1001 | Z := Q1 != Q2 |
| Cg      | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 1010 | Z := Q1 > Q2 |
| Cl      | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 1011 | Z := Q1 < Q2 |
| Cgu     | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 1100 | Z := Q1 > Q2 <br>(Hinweis: Q1 und Q2 werden als <br>vorzeichenlose Ganzzahlen interpretiert)|
| Clu     | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 1101 | Z := Q1 < Q2 <br>(Hinweis: Q1 und Q2 werden als <br>vorzeichenlose Ganzzahlen interpretiert)|
| IToF    | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 1110 | Zf := (float)Q1 |
| UIToF   | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 1111 | Zf := (float)Q1 <br>(Hinweis: Q1 wird als <br>vorzeichenlose Ganzzahl interpretiert)|
| Not     | R | 000000 xxxxx xxxxx zzzzz zzzzz 01 0000 | Z := ~Q1 |
| And     | R | 000000 xxxxx xxxxx xxxxx zzzzz 01 0001 | Z := Q1 & Q2|
| Or      | R | 000000 xxxxx xxxxx xxxxx zzzzz 01 0010 | Z := Q1 \| Q2 |
| Xor     | R | 000000 xxxxx xxxxx xxxxx zzzzz 01 0011 | Z := Q1 ^ Q2 |
| Xnor    | R | 000000 xxxxx xxxxx xxxxx zzzzz 01 0100 | Z := !(Q1 ^ Q2) |
| Sll     | R | 000000 xxxxx xxxxx xxxxx zzzzz 01 0110 | Z := Q1 << Q2 |
| Srl     | R | 000000 xxxxx xxxxx xxxxx zzzzz 01 0111 | Z := Q1 >> Q2 |
| Add.s   | R | 000000 xxxxx xxxxx xxxxx zzzzz 10 0000 | Zf := Qf1 + Qf2 |
| Sub.s   | R | 000000 xxxxx xxxxx xxxxx zzzzz 10 0001 | Zf := Qf1 - Qf2 |
| Mul.s   | R | 000000 xxxxx xxxxx xxxxx zzzzz 10 0010 | Zf := Qf1 · Qf2 |
| Squrt.s | R | 000000 xxxxx xxxxx zzzzz zzzzz 10 0011 | Zf := √Qf1 |
| Div.s   | R | 000000 xxxxx xxxxx xxxxx zzzzz 10 0100 | Zf := Qf1 : Qf2 |
| Ce.s    | R | 000000 xxxxx xxxxx xxxxx zzzzz 10 1000 | Z := Qf1 == Qf2 |
| Cne.s   | R | 000000 xxxxx xxxxx xxxxx zzzzz 10 1001 | Z := Qf1 != Qf2 |
| Cg.s    | R | 000000 xxxxx xxxxx xxxxx zzzzz 10 1010 | Z := Qf1 > Qf2 |
| Cl.s    | R | 000000 xxxxx xxxxx xxxxx zzzzz 10 1011 | Z := Qf1 < Qf2 |
| FToI    | R | 000000 xxxxx xxxxx xxxxx zzzzz 10 1110 | Z := (int)Qf1 |
| FToUI   | R | 000000 xxxxx xxxxx xxxxx zzzzz 10 1111 | Z := (unsigned int)Qf1 |
| ResetBP | R | 000001 zzzzz zzzzz zzzzz zzzzz zz zzzz | BP = 0 |
| Addi    | I | 100000 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 + IMO |
| Subi    | I | 100001 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 - IMO |
| Muli    | I | 100010 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 · IMO |
| Divi    | I | 100100 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 : IMO |
| Modi    | I | 100101 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 mod IMO |
| Slai    | I | 100110 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 · 2^(IMO) |
| Srai    | I | 100111 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 : 2^(IMO) |
| Cei     | I | 101000 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 == IMO |
| Cnei    | I | 101001 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 != IMO |
| Cgi     | I | 101010 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 > IMO |
| Cli     | I | 101011 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 < IMO |
| Cgui    | I | 101100 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 > IMO <br>(Hinweis: Q1 wird als <br>vorzeichenlose Ganzzahl interpretiert)|
| Clui    | I | 101101 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 < IMO <br>(Hinweis: Q1 wird als <br>vorzeichenlose Ganzzahl interpretiert)|
| Addis   | I | 110000 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 + (IMO << 16) |
| Andi    | I | 110001 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 & IMO |
| Ori     | I | 110010 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 \| IMO |
| Xori    | I | 110011 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 ^ IMO |
| Xnori   | I | 110100 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := !(Q1 ^ IMO) |
| Slli    | I | 110110 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 << IMO |
| Srli    | I | 110111 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := Q1 >> IMO |
| Load    | I | 111000 xxxxx xxxxx xxxxxxxxxxxxxxxx | Z := RAM[Q1 + IMO] |
| Load.s  | I | 111001 xxxxx xxxxx xxxxxxxxxxxxxxxx | Zf := RAM[Q1 + IMO] |
| Store   | I | 111010 xxxxx xxxxx xxxxxxxxxxxxxxxx | RAM[Q1 + IMO] := Z |
| Store.s | I | 111011 xxxxx xxxxx xxxxxxxxxxxxxxxx | RAM[Q1 + IMO] := Zf |
| Jreg    | I | 111100 zzzzz xxxxx zzzzzzzzzzzzzzzz | PC := Q1 |
| Bez     | I | 111101 zzzzz xxxxx xxxxxxxxxxxxxxxx | Falls Q1 == 0, dann PC := PC + IMO |
| Bnez    | I | 111110 zzzzz xxxxx xxxxxxxxxxxxxxxx | Falls Q1 != 0, dann PC := PC + IMO |
| Jal     | I | 111111 xxxxx zzzzz xxxxxxxxxxxxxxxx | Z := PC, PC := PC + IMO|
| Jmp     | J | 010000 xxxxxxxxxxxxxxxxxxxxxxxxxx   | PC := PC + IMO |
