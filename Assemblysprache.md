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
* **Allgemeine Register**: R0, R1, R2, ..., R31
* **Float Register**: F0, F1, F2, ..., F31
* **R1**  Ein allgemeines Register (Quelle 1)
* **R2**  Ein zweites allgemeines Register (Quelle 2)
* **F1**  Ein Float Register (Quelle 1)
* **F2**  Ein zweites Float Register (Quelle 2)
* **Z**   Ein allgemeines Register (Ziel der Operation)
* **ZF**  Ein Float Register (Ziel der Operation)
* **I**   Ein Immediateoperand

Datentypen:
* **Bitstring**  32 zusammenhängende Bits
* **Int**  Eine Ganzzahl im Bereich [-32768:32767]
* **Uint**  Eine natürliche Zahl im Bereich [0:65535]
* **Bool**  Ein Wahrheitswert. 0 entspricht Falsch. Alles andere entspricht Wahr.
* **Float**  Eine 32-Bit große Gleitkommezahl nach dem IEEE-754 Standard

| Syntax | Datentypen | Kurzbeschreibung |
| :-| :-| :-| 
| Add Z, R1, R2       | Int, Int, Int  | Z := R1 + R2                    |
| Sub Z, R1, R2       | Int, Int, Int  | Z := R1 - R2                    |
| Mul Z, R1, R2       | Int, Int, Int  | Z := R1 * R2                    |
| Sqrt Z, R1          | Int, Int  | Z := √R1                        |
| Div Z, R1, R2       | Int, Int, Int  | Z := R1 / R2                    |
| Mod Z, R1, R2       | Int, Int, Int  | Z := R1 mod R2                  |
| Sla Z, R1, R2       | Int, Int, Int  | Z := R1 <<< R2                  |
| Sra Z, R1, R2       | Int, Int, Int  | Z := R1 >>> R2                  |
| Ce Z, R1, R2        | Bool, Int, Int  | Z := R1 == R2                  |
| Cne Z, R1, R2       | Bool, Int, Int  | Z := R1 != R2                  |
| Cg Z, R1, R2        | Bool, Int, Int  | Z := R1 > R2                   |
| Cge Z, R1, R2       | Bool, Int, Int  | Z := R1 >= R2                  |
| Cl Z, R1, R2        | Bool, Int, Int  | Z := R1 < R2                   |
| Cle Z, R1, R2       | Bool, Int, Int  | Z := R1 <= R2                  |
| Cgu Z, R1, R2       | Bool, Uint, Uint | Z := R1 > R2                  |
| Cgeu Z, R1, R2      | Bool, Uint, Uint | Z := R1 >= R2                 |
| Clu Z, R1, R2       | Bool, Uint, Uint | Z := R1 < R2                  |
| Cleu Z, R1, R2      | Bool, Uint, Uint | Z := R1 <= R2                 |
| Itof ZF, R1         | Float, Int  | ZF := (float)R1               |
| Uitof ZF, R1        | Float, Uint  | ZF := (float)R1              |
| Not Z, R1          | Bitstring, Bitstring | Z := ~R1              |
| And Z, R1, R2       | Bitstring, Bitstring, Bitstring | Z := R1 & R2         |
| Or  Z, R1, R2       | Bitstring, Bitstring, Bitstring | Z := R1 | R2         |
| Xor  Z, R1, R2      | Bitstring, Bitstring, Bitstring | Z := R1 ^ R2         |
| Xnor  Z, R1, R2     | Bitstring, Bitstring, Bitstring | Z := !(R1 ^ R2)      |
| Sll  Z, R1, R2      | Bitstring, Bitstring, Int| Z := R1 << R2       |
| Srl  Z, R1, R2      | Bitstring, Bitstring, Int| Z := R1 >> R2       |
| Add.s ZF, F1, F2     | Float, Float, Float | ZF := F1 + F2               |
| Sub.s ZF, F1, F2     | Float, Float, Float | ZF := F1 - F2               |
| Mul.s ZF, F1, F2     | Float, Float, Float | ZF := F1 * F2               |
| Sqrt.s ZF, F1, F2    | Float, Float | ZF := √F1                   |
| Div.s ZF, F1, F2     | Float, Float, Float | ZF := F1 / F2               |
| Ce.s Z, F1, F2      | Bool, Float, Float | Z := F1 == F2                 |
| Cne.s Z, F1, F2     | Bool, Float, Float | Z := F1 != F2                 |
| Cg.s Z, F1, F2      | Bool, Float, Float | Z := F1 > F2                  |
| Cge.s Z, F1, F2     | Bool, Float, Float | Z := F1 >= F2                 |
| Cl.s Z, F1, F2      | Bool, Float, Float | Z := F1 < F2                  |
| Cle.s Z, F1, F2     | Bool, Float, Float | Z := F1 <= F2                 |
| Ftoi Z, F1         | Int, Float  | Z := (int)F1                   |
| Ftoui Z, F1        | Uint, Float  | Z := (unsigned int)F1         |
| Addi Z, R1, I      | Int, Int, Int | Z := R1 + I                       |
| Subi Z, R1, I      | Int, Int, Int | Z := R1 - I                       |
| Muli Z, R1, I      | Int, Int, Int | Z := R1 * I                       |
| Divi Z, R1, I      | Int, Int, Int | Z := R1 / I                       |
| Modi Z, R1, I      | Int, Int, Int | Z := R1 mod I                     |
| Slai Z, R1, I      | Int, Int, Int | Z := R1 <<< I                     |
| Srai Z, R1, I      | Int, Int, Int | Z := R1 >>> I                     |
| Cei Z, R1, I       | Bool, Int, Int | Z := R1 == I                     |
| Cnei Z, R1, I      | Bool, Int, Int | Z := R1 != I                     |
| Cgi Z, R1, I       | Bool, Int, Int | Z := R1 > I                      |
| Cgei Z, R1, I      | Bool, Int, Int² | Z := R1 >= I                    |
| Cli Z, R1, I       | Bool, Int, Int | Z := R1 < I                      |
| Clei Z, R1, I      | Bool, Int, Int³ | Z := R1 <= I                    |
| Cgui Z, R1, I      | Bool, Uint, Uint | Z := R1 > I                    |
| Cgeui Z, R1, I     | Bool, Uint, Uint⁴ | Z := R1 >= I                  |
| Clui Z, R1, I      | Bool, Uint, Uint | Z := R1 < I                    |
| Cleui Z, R1, I     | Bool, Uint, Uint⁵ | Z := R1 <= I                  |
| Addis Z, R1, I     | Int, Int, Int | Z := R1 + (I << 16)               |
| Andi Z, R1, I      | Bitstring, Bitstring, Bitstring | Z := R1 & I           |
| Ori Z, R1, I       | Bitstring, Bitstring, Bitstring | Z := R1 | I           |
| Xori Z, R1, I      | Bitstring, Bitstring, Bitstring | Z := R1 ^ I           |
| Xnori Z, R1, I     | Bitstring, Bitstring, Bitstring | Z := !(R1 ^ I)        |
| Slli Z, R1, I      | Bitstring, Bitstring, Int | Z := R1 << I         |
| Srli Z, R1, I      | Bitstring, Bitstring, Int | Z := R1 >> I         |
| Load Z, R1, I      | Int, Int, Int  | Z := RAM[R1 + I]                 |
| Load.s ZF, R1, I    | Float, Int, Int  | ZF := RAM[R1 + I]             |
| Store Z, R1, I     | Int, Bitstring, Int | RAM[Z + I] := R1                 |
| Store.s Z, F1, I   | Int, Bitstring, Float  | RAM[Z + I] := F1              |
| Jreg R1            | Uint | Springe zu R1                        |
| Bez R1, I          | Int | Falls R1 == 0, springe zu I           |
| Bnez R1, I         | Int | Falls R1 != 0, springe zu I           |
| Jal Z, I          | Uint, Int | Z := PC und springe danach zu I  |
| Jmp I             | Int¹ | Springe zu I                          |

1. Int muss hier in [-2<sup>26</sup>:2<sup>26</sup>-1]) sein
2. Int muss in [-32767:32768] sein
3. Int muss in [-32769:32766] sein
4. Int muss in [1:65536] sein
5. Int muss in [-1:65534] sein