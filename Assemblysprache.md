Dieser Artikel beschreibt die Assemblysprache für den Hans. Der Syntax richtet sich nach dem Standardsyntax von vasm, welches in der [Dokumentation für vasm](http://sun.hasenbraten.de/vasm/release/vasm.pdf) beschrieben ist. Dort ist auch eine vollständige Liste mit allen Assembler-Anweisungen ("Directives"), die unterstützt werden. Dieser Artikel fasst das Grundlegendste vom Syntax zusammen und gibt eine Liste mit allen unterstützten Assemblerbefehlen.

Bei den Befehlen der Assemblysprache gibt es einige "Pseudobefehle" (z.B. cge, cle). Diese existieren im Befehlssatz des Prozessors nicht, aber können vollständig durch zwielichtige Tricks trotzdem mit einem Hardwarebefehl dargestellt werden (z.B. cge A, X, Y <==> cl A, Y, X).

# Syntax
Die Großschreibung der Mnemoniks, einschließlich der Registernamen (z.B. R14, r14), ist irrelevant.
Die Assemblysprache unterstützt:
1. 32 Allgemeineregister. Diese werden mit einem vorangehenden 'R' und einer Nummer zwischen 0 und 31 angesprochen. "R0" hat die Besonderheit, dass es ein Nullregister ist. Das bedeutet, sein Wert ist immer 0, und alle Veränderungen am Wert des Nullregisters sind wirkungslos.
2. 32 Gleitkommaregister. Diese werden mit einem vorangehenden 'F' und einer Nummer zwischen 0 und 31 angesprochen.
2. Immediateoperanden. Alle Immediateoperanden sind vorzeichenbehaftet und haben, mit Ausnahme des Jmp-Befehls, einen Wertebereich von -2<sup>16</sup> bis 2<sup>16</sup>-1. Der Immediate beim Jmp-Befehl hat einen Wertebreich von -2<sup>26</sup> bis 2<sup>26</sup>-1.
2. Labels
2. Sections
2. @l, @h, @ha
2. Erklären, dass Store vertauscht ist
2. Kommentare mit ';'
2. Erkläre Scope von Labels und Symbolen

## Beispiel
Dieses Beispiel berechnet die Gaußsumme auf naive Weiße, indem alle Zahlen bis zur gewünschten Zahl aufaddiert werden.
```
.section .text     ;Markiere, das der kommende Code im ".test" Abschnitt liegt
.set Startwert, 15 ;Erstelle eine Konstante mit dem Wert 15 und dem Namen Startwert

;Initialisiere die benötigten Register
Addi R2, R0, Startwert ;Setze den Startwert
Add R1, R0, R0         ;Setze R1 auf 0

Summieren:             ;Erstelle ein Label, um später hierher zurückzuspringen
Add R1, R1, R2         ;Summiere auf
Subi R2, R2, 1         ;Reduziere den Zähler um eins
Ce R3, R2, R0          ;Vergleiche, ob der Zähler gleich 0 ist
Bez R3, Summieren      ;Falls der Vergleich "falsch" ergeben hat, summiere erneut auf

jmp -1                 ;"Beende" das Programm

```

# Assemblybefehle
Die Mnemoniks für die Assemblersprache stimmen mit den "Kurznamen" der Befehle im [Befehlssatz](https://github.com/Byter64/Hans/wiki/Befehlssatz) überein, sofern das Mnemonik ein Äquivalent im Befehlssatz hat. Im Befehlssatz kann die Funktion eines Befehls nachgeschaut werden.

Kurzerklärung:
* **R**   Ein Allgemeinregister muss hier angegeben werden
* **F**   Ein Gleitkommaregister muss hier angegeben werden
* **I16**   Ein 16-Bit großer Immediateoperand muss hier angegeben werden
* **I16U**   Ein 16-Bit großer unsigned Immediateoperand muss hier angegeben werden
* **I26**   Ein 26-Bit großer Immediateoperand muss hier angegeben werden

| Syntax | Befehlssatzumsetzung | Kurzbeschreibung |
| :-| :-| :-| 
| Add R, R, R       |   |   |
| Sub R, R, R       |   |   |
| Mul R, R, R       |   |   |
| Sqrt R, R         |   |   |
| Div R, R, R       |   |   |
| Mod R, R, R       |   |   |
| Sla R, R, R       |   |   |
| Sra R, R, R       |   |   |
| Ce R, R, R        |   |   |
| Cne R, R, R       |   |   |
| Cg R, R, R        |   |   |
| Cge R, R, R       |   |   |
| Cl R, R, R        |   |   |
| Cle R, R, R       |   |   |
| Cgu R, R, R       |   |   |
| Cgeu R, R, R      |   |   |
| Clu R, R, R       |   |   |
| Cleu R, R, R      |   |   |
| Itof F, R         |   |   |
| Uitof F, R        |   |   |
| Not R, R          |   |   |
| And R, R, R       |   |   |
| Or  R, R, R       |   |   |
| Xor  R, R, R      |   |   |
| Xnor  R, R, R     |   |   |
| Sll  R, R, R      |   |   |
| Srl  R, R, R      |   |   |
| Add.s F, F, F     |   |   |
| Sub.s F, F, F     |   |   |
| Mul.s F, F, F     |   |   |
| Sqrt.s F, F, F    |   |   |
| Div.s F, F, F     |   |   |
| Ce.s R, F, F      |   |   |
| Cne.s R, F, F     |   |   |
| Cg.s R, F, F      |   |   |
| Cge.s R, F, F     |   |   |
| Cl.s R, F, F      |   |   |
| Cle.s R, F, F     |   |   |
| Ftoi R, F         |   |   |
| Ftoui R, F        |   |   |
| Addi R, R, I16    |   |   |
| Subi R, R, I16    |   |   |
| Muli R, R, I16    |   |   |
| Divi R, R, I16    |   |   |
| Modi R, R, I16    |   |   |
| Slai R, R, I16    |   |   |
| Srai R, R, I16    |   |   |
| Cei R, R, I16     |   |   |
| Cnei R, R, I16    |   |   |
| Cgi R, R, I16     |   |   |
| Cgei R, R, I16    |   |   |
| Cli R, R, I16     |   |   |
| Clei R, R, I16    |   |   |
| Cgui R, R, I16    |   |   |
| Cgeui R, R, I16   |   |   |
| Clui R, R, I16    |   |   |
| Cleui R, R, I16   |   |   |
| Addis R, R, I16   |   |   |
| Andi R, R, I16    |   |   |
| Ori R, R, I16     |   |   |
| Xori R, R, I16    |   |   |
| Xnori R, R, I16   |   |   |
| Slli R, R, I16    |   |   |
| Srli R, R, I16    |   |   |
| Load R, R, I16    |   |   |
| Load.s F, R, I16  |   |   |
| Store R, R, I16   |   |   |
| Store.s R, F, I16 |   |   |
| Jreg R            |   |   |
| Bez R, I16        |   |   |
| Bnez R, I16       |   |   |
| Jal R, I16        |   |   |
| Jmp I26           |   |   |