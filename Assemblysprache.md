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
* **R**   Ein Allgemeinregister muss hier angegeben werden
* **F**   Ein Gleitkommaregister muss hier angegeben werden
* **I**   Ein Immediateoperand muss hier angegeben werden
* **Z**   Das erste angegebene Register
* **Q1**  Das zweite angegebene Register (bei Bez und Bnez das erste)
* **Q2** Des dritte angegebene Register

| Syntax | Datentyp (Ergebnis/Operanden) | Kurzbeschreibung |
| :-| :-| :-| 
| Add R, R, R       | Int/Int  | Z := Q1 + Q2                     |
| Sub R, R, R       | Int/Int  | Z := Q1 - Q2                     |
| Mul R, R, R       | Int/Int  | Z := Q1 * Q2                     |
| Sqrt R, R         | Int/Int  | Z := √Q1                         |
| Div R, R, R       | Int/Int  | Z := Q1 / Q2                     |
| Mod R, R, R       | Int/Int  | Z := Q1 mod Q2                   |
| Sla R, R, R       | Int/Int  | Z := Q1 <<< Q2                   |
| Sra R, R, R       | Int/Int  | Z := Q1 >>> Q2                   |
| Ce R, R, R        | Bool/Int  | Z := Q1 == Q2                   |
| Cne R, R, R       | Bool/Int  | Z := Q1 != Q2                   |
| Cg R, R, R        | Bool/Int  | Z := Q1 > Q2                    |
| Cge R, R, R       | Bool/Int  | Z := Q1 >= Q2                   |
| Cl R, R, R        | Bool/Int  | Z := Q1 < Q2                    |
| Cle R, R, R       | Bool/Int  | Z := Q1 <= Q2                   |
| Cgu R, R, R       | Bool/Uint  | Z := Q1 > Q2                   |
| Cgeu R, R, R      | Bool/Uint  | Z := Q1 >= Q2                  |
| Clu R, R, R       | Bool/Uint  | Z := Q1 < Q2                   |
| Cleu R, R, R      | Bool/Uint  | Z := Q1 <= Q2                  |
| Itof F, R         | Float/Int  | Z := (float)Q1                 |
| Uitof F, R        | Float/Uint  | Z := (float)Q1                |
| Not R, R          | Bitstring/Bitstring | Z := ~Q1              |
| And R, R, R       | Bitstring/Bitstring | Z := Q1 & Q2          |
| Or  R, R, R       | Bitstring/Bitstring | Z := Q1 | Q2          |
| Xor  R, R, R      | Bitstring/Bitstring | Z := Q1 ^ Q2          |
| Xnor  R, R, R     | Bitstring/Bitstring | Z := !(Q1 ^ Q2)       |
| Sll  R, R, R      | Bitstring/Bitstring¹ | Z := Q1 << Q2        |
| Srl  R, R, R      | Bitstring/Bitstring¹ | Z := Q1 >> Q2        |
| Add.s F, F, F     | Float/Float | Z := Q1 + Q2                  |
| Sub.s F, F, F     | Float/Float | Z := Q1 - Q2                  |
| Mul.s F, F, F     | Float/Float | Z := Q1 * Q2                  |
| Sqrt.s F, F, F    | Float/Float | Z := √Q1                      |
| Div.s F, F, F     | Float/Float | Z := Q1 / Q2                  |
| Ce.s R, F, F      | Bool/Float | Z := Q1 == Q2                  |
| Cne.s R, F, F     | Bool/Float | Z := Q1 != Q2                  |
| Cg.s R, F, F      | Bool/Float | Z := Q1 > Q2                   |
| Cge.s R, F, F     | Bool/Float | Z := Q1 >= Q2                  |
| Cl.s R, F, F      | Bool/Float | Z := Q1 < Q2                   |
| Cle.s R, F, F     | Bool/Float | Z := Q1 <= Q2                  |
| Ftoi R, F         | Int/Float  | Z := (int)Q1                   |
| Ftoui R, F        | Uint/Float  | Z := (unsigned int)Q1         |
| Addi R, R, I      | Int/Int | Z := Q1 + I                       |
| Subi R, R, I      | Int/Int | Z := Q1 - I                       |
| Muli R, R, I      | Int/Int | Z := Q1 * I                       |
| Divi R, R, I      | Int/Int | Z := Q1 / I                       |
| Modi R, R, I      | Int/Int | Z := Q1 mod I                     |
| Slai R, R, I      | Int/Int | Z := Q1 <<< I                     |
| Srai R, R, I      | Int/Int | Z := Q1 >>> I                     |
| Cei R, R, I       | Bool/Int | Z := Q1 == I                     |
| Cnei R, R, I      | Bool/Int | Z := Q1 != I                     |
| Cgi R, R, I       | Bool/Int | Z := Q1 > I                      |
| Cgei R, R, I      | Bool/Int⁵ | Z := Q1 >= I                    |
| Cli R, R, I       | Bool/Int | Z := Q1 < I                      |
| Clei R, R, I      | Bool/Int⁶ | Z := Q1 <= I                    |
| Cgui R, R, I      | Bool/Uint | Z := Q1 > I                     |
| Cgeui R, R, I     | Bool/Uint⁷ | Z := Q1 >= I                   |
| Clui R, R, I      | Bool/Uint | Z := Q1 < I                     |
| Cleui R, R, I     | Bool/Uint⁸ | Z := Q1 <= I                   |
| Addis R, R, I     | Int/Int | Z := Q1 + (I << 16)               |
| Andi R, R, I      | Bitstring/Bitstring | Z := Q1 & I           |
| Ori R, R, I       | Bitstring/Bitstring | Z := Q1 | I           |
| Xori R, R, I      | Bitstring/Bitstring | Z := Q1 ^ I           |
| Xnori R, R, I     | Bitstring/Bitstring | Z := !(Q1 ^ I)        |
| Slli R, R, I      | Bitstring/Bitstring¹ | Z := Q1 << I         |
| Srli R, R, I      | Bitstring/Bitstring¹ | Z := Q1 >> I         |
| Load R, R, I      | Int/Int  | Z := RAM[Q1 + I]                 |
| Load.s F, R, I    | Float/Int  | Z := RAM[Q1 + I]               |
| Store R, R, I     | Int/Int² | RAM[Z + I] := Q1                 |
| Store.s R, F, I   | Int/Float³  | RAM[Z + I] := Q1              |
| Jreg R            | Int | PC := Z                               |
| Bez R, I          | Int | Falls Q1 == 0, dann springe zu I      |
| Bnez R, I         | Int | Falls Q1 != 0, dann springe zu I      |
| Jal R, I          | Int/Int | Z := PC und springe danach zu I   |
| Jmp I             | Int⁴ | Springe zu I                         |

¹Q2 wird als Int interpretiert.

²der Datentyp von Q1 ist hier egal. I ist int.

³der Datentyp von I ist int.

⁴I ist hier ein 26-Bit Int (Wertebereich: [-2<sup>26</sup>:2<sup>26</sup>-1])

⁵I muss in [-32767:32768] sein

⁶I muss in [-32769:32766] sein

⁷I muss in [1:65536] sein

⁸I muss in [-1:65534] sein