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
| Add | R | bla | bla |
| Add | R | bla | bla |
| Add | R | bla | bla |
| Add | R | bla | bla |
| Add | R | bla | bla || Add | R | bla | bla |