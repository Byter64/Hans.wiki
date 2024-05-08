Dieser Artikel beschreibt die Assemblysprache für den Hans. Der Syntax richtet sich nach dem Standardsyntax von vasm, welches in der [Dokumentation für vasm](http://sun.hasenbraten.de/vasm/release/vasm.pdf) beschrieben ist. Dort ist auch eine vollständige Liste mit allen Assembler-Anweisungen ("Directives"), die unterstützt werden. Dieser Artikel fasst das Grundlegendste vom Syntax zusammen und gibt eine Liste mit allen unterstützten Assemblerbefehlen.

Bei den Befehlen der Assemblysprache gibt es einige "Pseudobefehle" (z.B. cge, cle). Diese existieren im Befehlssatz des Prozessors nicht, aber können vollständig durch zwielichtige Tricks trotzdem mit einem Hardwarebefehl dargestellt werden (z.B. cge A, X, Y <==> cl A, Y, X).

# Syntax
Die Großschreibung der Mnemoniks, einschließlich der Registernamen (z.B. R14, r14), ist irrelevant.
Die Assemblysprache unterstützt:
1. 32 Allgemeineregister. Diese werden mit einem vorangehenden 'R' und einer Nummer zwischen 0 und 31 angesprochen. "R0" hat die Besonderheit, dass es ein Nullregister ist. Das bedeutet, sein Wert ist immer 0, und alle Veränderungen am Wert des Nullregisters sind wirkungslos.
2. 32 Gleitkommaregister. Diese werden mit einem vorangehenden 'F' und einer Nummer zwischen 0 und 31 angesprochen.
2. Immediateoperanden. Soweit nicht anders vermerkt sind alle Immediates vorzeichenbehaftet und müssen in [-2<sup>16</sup>:2<sup>16</sup>-1] sein.
2. Labels. Diese Markieren eine Stelle im Code und sollten immer bei Sprungbefehlen verwendet werden.
2. Abschnitte. Ein Abschnitt bildet einen in sich abgeschlossenen Codeblock. Abschnitte können zur Strukturierung des Codes verwendet werden. Es muss aber dabei beachtet werden, dass Symbolnamen (einschließlich Labeln) abschnittübergreifend einmalig sein müssen.
2. @l, @h, @ha. Dies sind Anhängsel an Symbole (und Konstanten), um die unteren 16-Bit (@l), die oberen 16-Bit (@h) und die oberen 16-Bit mit algebraischer Korrektur (@ha) auszuwählen. Diese werden hauptsächlich in Kombination mit dem Addis Befehl verwendet, um eine Adresse vollständig in ein Register zu laden.
2. Kommentare. Diese werden mit ';' begonnen. Alles ab ';' wird in der Zeile als Kommentar angesehen.

## Beispiel
Dieses Beispiel berechnet die Gaußsumme auf naive Weiße, indem alle Zahlen bis zur gewünschten Zahl aufaddiert werden.

Hinweis für Neulinge das Assemblys: Add R1, R0, R0 ist zu lesen als "R1 := R0 + R0" bzw. "R1 wird zu R0 plus R0"

```asm
.section .Mathe     ;Markiere, das der kommende Code im ".Mathe" Abschnitt liegt
.set Startwert, 15 ;Erstelle ein Symbol mit dem Wert 15 und dem Namen "Startwert"

;Initialisiere die benötigten Register
Addi R2, R0, Startwert ;Setze R2 auf den Startwert (unser "Zähler")
Add R1, R0, R0         ;Setze R1 auf 0

Summieren:             ;Erstelle ein Label (ein Label ist gleichzeitig ein Symbol), um später hierher zurückzuspringen
Add R1, R1, R2         ;Summiere auf
Subi R2, R2, 1         ;Reduziere den Zähler um eins
Bnez R2, Summieren     ;Falls R2 != 0, summiere erneut auf

Ende: 
jmp Ende                 ;"Beende" das Programm

```

# Assemblybefehle
Die Mnemoniks für die Assemblersprache stimmen mit den "Kurznamen" der Befehle im [Befehlssatz](https://github.com/Byter64/Hans/wiki/Befehlssatz) überein, sofern das Mnemonik ein Äquivalent im Befehlssatz hat.

Kurzerklärung:
* **R1**  Ein allgemeines Register (Quelle 1)
* **R2**  Ein zweites allgemeines Register (Quelle 2)
* **F1**  Ein Float Register (Quelle 1)
* **F2**  Ein zweites Float Register (Quelle 2)
* **Z**   Ein allgemeines Register (Ziel der Operation)
* **ZF**  Ein Float Register (Ziel der Operation)
* **I**   Ein Immediateoperand

| Syntax | Datentyp (Ergebnis/Operanden) | Kurzbeschreibung |
| :-| :-| :-| 
| Add Z, Q1, Q2       | Int/Int  | Z := Q1 + Q2                    |
| Sub Z, Q1, Q2       | Int/Int  | Z := Q1 - Q2                    |
| Mul Z, Q1, Q2       | Int/Int  | Z := Q1 * Q2                    |
| Sqrt Z, Q1         | Int/Int  | Z := √Q1                         |
| Div Z, Q1, Q2       | Int/Int  | Z := Q1 / Q2                    |
| Mod Z, Q1, Q2       | Int/Int  | Z := Q1 mod Q2                  |
| Sla Z, Q1, Q2       | Int/Int  | Z := Q1 <<< Q2                  |
| Sra Z, Q1, Q2       | Int/Int  | Z := Q1 >>> Q2                  |
| Ce Z, Q1, Q2        | Bool/Int  | Z := Q1 == Q2                  |
| Cne Z, Q1, Q2       | Bool/Int  | Z := Q1 != Q2                  |
| Cg Z, Q1, Q2        | Bool/Int  | Z := Q1 > Q2                   |
| Cge Z, Q1, Q2       | Bool/Int  | Z := Q1 >= Q2                  |
| Cl Z, Q1, Q2        | Bool/Int  | Z := Q1 < Q2                   |
| Cle Z, Q1, Q2       | Bool/Int  | Z := Q1 <= Q2                  |
| Cgu Z, Q1, Q2       | Bool/Uint  | Z := Q1 > Q2                  |
| Cgeu Z, Q1, Q2      | Bool/Uint  | Z := Q1 >= Q2                 |
| Clu Z, Q1, Q2       | Bool/Uint  | Z := Q1 < Q2                  |
| Cleu Z, Q1, Q2      | Bool/Uint  | Z := Q1 <= Q2                 |
| Itof ZF, Q1         | Float/Int  | Z := (float)Q1                |
| Uitof ZF, Q1        | Float/Uint  | Z := (float)Q1               |
| Not Z, Q1          | Bitstring/Bitstring | Z := ~Q1              |
| And Z, Q1, Q2       | Bitstring/Bitstring | Z := Q1 & Q2         |
| Or  Z, Q1, Q2       | Bitstring/Bitstring | Z := Q1 | Q2         |
| Xor  Z, Q1, Q2      | Bitstring/Bitstring | Z := Q1 ^ Q2         |
| Xnor  Z, Q1, Q2     | Bitstring/Bitstring | Z := !(Q1 ^ Q2)      |
| Sll  Z, Q1, Q2      | Bitstring/Bitstring¹ | Z := Q1 << Q2       |
| Srl  Z, Q1, Q2      | Bitstring/Bitstring¹ | Z := Q1 >> Q2       |
| Add.s ZF, F1, F2     | Float/Float | Z := Q1 + Q2                |
| Sub.s ZF, F1, F2     | Float/Float | Z := Q1 - Q2                |
| Mul.s ZF, F1, F2     | Float/Float | Z := Q1 * Q2                |
| Sqrt.s ZF, F1, F2    | Float/Float | Z := √Q1                    |
| Div.s ZF, F1, F2     | Float/Float | Z := Q1 / Q2                |
| Ce.s Z, F1, F2      | Bool/Float | Z := Q1 == Q2                 |
| Cne.s Z, F1, F2     | Bool/Float | Z := Q1 != Q2                 |
| Cg.s Z, F1, F2      | Bool/Float | Z := Q1 > Q2                  |
| Cge.s Z, F1, F2     | Bool/Float | Z := Q1 >= Q2                 |
| Cl.s Z, F1, F2      | Bool/Float | Z := Q1 < Q2                  |
| Cle.s Z, F1, F2     | Bool/Float | Z := Q1 <= Q2                 |
| Ftoi Z, F1         | Int/Float  | Z := (int)Q1                   |
| Ftoui Z, F1        | Uint/Float  | Z := (unsigned int)Q1         |
| Addi Z, Q1, I      | Int/Int | Z := Q1 + I                       |
| Subi Z, Q1, I      | Int/Int | Z := Q1 - I                       |
| Muli Z, Q1, I      | Int/Int | Z := Q1 * I                       |
| Divi Z, Q1, I      | Int/Int | Z := Q1 / I                       |
| Modi Z, Q1, I      | Int/Int | Z := Q1 mod I                     |
| Slai Z, Q1, I      | Int/Int | Z := Q1 <<< I                     |
| Srai Z, Q1, I      | Int/Int | Z := Q1 >>> I                     |
| Cei Z, Q1, I       | Bool/Int | Z := Q1 == I                     |
| Cnei Z, Q1, I      | Bool/Int | Z := Q1 != I                     |
| Cgi Z, Q1, I       | Bool/Int | Z := Q1 > I                      |
| Cgei Z, Q1, I      | Bool/Int⁵ | Z := Q1 >= I                    |
| Cli Z, Q1, I       | Bool/Int | Z := Q1 < I                      |
| Clei Z, Q1, I      | Bool/Int⁶ | Z := Q1 <= I                    |
| Cgui Z, Q1, I      | Bool/Uint | Z := Q1 > I                     |
| Cgeui Z, Q1, I     | Bool/Uint⁷ | Z := Q1 >= I                   |
| Clui Z, Q1, I      | Bool/Uint | Z := Q1 < I                     |
| Cleui Z, Q1, I     | Bool/Uint⁸ | Z := Q1 <= I                   |
| Addis Z, Q1, I     | Int/Int | Z := Q1 + (I << 16)               |
| Andi Z, Q1, I      | Bitstring/Bitstring | Z := Q1 & I           |
| Ori Z, Q1, I       | Bitstring/Bitstring | Z := Q1 | I           |
| Xori Z, Q1, I      | Bitstring/Bitstring | Z := Q1 ^ I           |
| Xnori Z, Q1, I     | Bitstring/Bitstring | Z := !(Q1 ^ I)        |
| Slli Z, Q1, I      | Bitstring/Bitstring¹ | Z := Q1 << I         |
| Srli Z, Q1, I      | Bitstring/Bitstring¹ | Z := Q1 >> I         |
| Load Z, Q1, I      | Int/Int  | Z := RAM[Q1 + I]                 |
| Load.s ZF, Q1, I    | Float/Int  | Z := RAM[Q1 + I]              |
| Store Z, Q1, I     | Int/Int² | RAM[Z + I] := Q1                 |
| Store.s Z, F1, I   | Int/Float³  | RAM[Z + I] := Q1              |
| Jreg Q1            | Int | PC := Z                               |
| Bez Q1, I          | Int | Falls Q1 == 0, dann springe zu I      |
| Bnez Q1, I         | Int | Falls Q1 != 0, dann springe zu I      |
| Jal Z, I          | Int/Int | Z := PC und springe danach zu I    |
| Jmp I             | Int⁴ | Springe zu I                          |

¹Q2 wird als Int interpretiert.

²der Datentyp von Q1 ist hier egal. I ist int.

³der Datentyp von I ist int.

⁴I ist hier ein 26-Bit Int (Wertebereich: [-2<sup>26</sup>:2<sup>26</sup>-1])

⁵I muss in [-32767:32768] sein

⁶I muss in [-32769:32766] sein

⁷I muss in [1:65536] sein

⁸I muss in [-1:65534] sein