# Aufbau
Hans ist ein RISC (reduced instruction set computer). Alle Befehle sind 32-Bit lang. Das höchstwertige Bit ist immer links und hat Index 31. Das niedrigstwertige Bit ist immer rechts und hat Index 0. Die Befehle sind in drei Kategorien unterteilt, die durch Bits 31:30 bestimmt sind. Beim Immediateformat wird Bit 30 für die Funktion benutzt.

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
| 01 | Intlogik |
| 10 | Floatarithmetik |
| 11 | frei |



### **Registerformat** (R)
Befehle im R-Format haben zwei **Quellregister** (Q-Reg) und ein **Zielregister** (Z-Reg). Es gibt keinen Immediateoperanden. Der OP-Code für die ALU sind im "Block" **Funktion** gespeichert.

| Bits  | - | 31:30    | 29:26  | 25:21      | 20:16  | 15:11  | 10:6   | 5:0      |
| :---: | :-: | :----: | :----: | :--------: | :----: | :----: | :----: | :------: |
| Zweck | - | Format   | frei   | Z-Register | Q1-Reg | Q2-Reg | frei   | Funktion |
| Größe | - | 2-Bits   | 4-Bits | 5-Bits     | 5-Bits | 5-Bits | 5-Bits | 6-Bits   |

### **Immediateformat** (I)
Befehle im I-Format haben ein **Quellregister** und ein **Zielregister**. Zusätzlich hat es einen 16-Bit **Immediateoperanden**, der vorzeichenbehaftet ist. Es gibt hier nur 5 Funktionsbits, weil Bit 5 eh immer 0 ist, da keine Floats im Immediateoperand unterstützt werden.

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
* **IMO** 	ist der Immediate Wert
* **x**	markiert Bits, die Eingaben darstellen
* **z**	markiert Bits, die Ignoriert werden

| Kurzname | Typ | Bitcode | Kurzbeschreibung |
| :-| :-: | :- | :- |
| Add     | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 0000 | bla |
| Sub     | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 0001 | bla |
| Mul     | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 0010 | bla |
| Sqrt    | R | 000000 xxxxx xxxxx zzzzz zzzzz 00 0011 | bla |
| Div     | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 0100 | bla |
| Mod     | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 0101 | bla |
| Sl      | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 0110 | bla |
| Sr      | R | 000000 xxxxx xxxxx xxxxx zzzzz 00 0111 | bla |
| Ce      | R | 000000 xxxxx xxxxx xxxxx zzzzz 01 0000 | bla |
| Cne     | R | 000000 xxxxx xxxxx xxxxx zzzzz 01 0001 | bla |
| Cg      | R | 000000 xxxxx xxxxx xxxxx zzzzz 01 0010 | bla |
| Cge     | R | 000000 xxxxx xxxxx xxxxx zzzzz 01 0011 | bla |
| Cl      | R | 000000 xxxxx xxxxx xxxxx zzzzz 01 0100 | bla |
| Cle     | R | 000000 xxxxx xxxxx xxxxx zzzzz 01 0101 | bla |
| Not     | R | 000000 xxxxx xxxxx zzzzz zzzzz 01 1000 | bla |
| And     | R | 000000 xxxxx xxxxx xxxxx zzzzz 01 1001 | bla |
| Or      | R | 000000 xxxxx xxxxx xxxxx zzzzz 01 1010 | bla |
| Xor     | R | 000000 xxxxx xxxxx xxxxx zzzzz 01 1011 | bla |
| Xnor    | R | 000000 xxxxx xxxxx xxxxx zzzzz 01 1100 | bla |
| Add.s   | R | 000000 xxxxx xxxxx xxxxx zzzzz 10 0000 | bla |
| Sub.s   | R | 000000 xxxxx xxxxx xxxxx zzzzz 10 0001 | bla |
| Mul.s   | R | 000000 xxxxx xxxxx xxxxx zzzzz 10 0010 | bla |
| Squrt.s | R | 000000 xxxxx xxxxx zzzzz zzzzz 10 0011 | bla |
| Div.s   | R | 000000 xxxxx xxxxx xxxxx zzzzz 10 0100 | bla |
| Addi    | I | 100000 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Subi    | I | 100001 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Muli    | I | 100010 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Divi    | I | 100100 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Modi    | I | 100101 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Sli     | I | 100110 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Sri     | I | 100111 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Cei     | I | 110000 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Cnei    | I | 110001 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Cgi     | I | 110010 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Cgei    | I | 110011 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Cli     | I | 110100 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Clei    | I | 110101 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Andi    | I | 111001 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Ori     | I | 111010 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Xori    | I | 111011 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Xnori   | I | 111100 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Ld      | I | 101010 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Ld.s    | I | 101011 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| St      | I | 101100 xxxxx xxxxx xxxxxxxxxxxxxxxx | bla |
| Jreg    | I | 101101 zzzzz xxxxx zzzzzzzzzzzzzzzz | bla |
| Bez     | I | 101110 zzzzz xxxxx xxxxxxxxxxxxxxxx | bla |
| Jal     | I | 101111 xxxxx zzzzz xxxxxxxxxxxxxxxx | bla |
| Jmp     | J | 010000 xxxxxxxxxxxxxxxxxxxxxxxxxx   | bla |
