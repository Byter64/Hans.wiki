Herzlich willkommen in unserem Wiki.

Wenn du ganz neu hier bist, lies am besten erstmal diese Seite.

Wenn du ein Programm für unseren Hans schreiben willst, schau am besten in die [Hans v1.0 Bedienungsanleitung](https://github.com/Byter64/Hans/wiki/Hans-v1.0-Bedienungsanleitung) rein. Zur Zeit steht nur [Assembly](https://github.com/Byter64/Hans/wiki/Assemblysprache) als Sprache zur Verfügung.

Wenn du mit dem Hardwareentwurf unseres Hans' arbeiten willst, schau dir **2. Hardware** in der Seitenleiste an.

Für einen Überblick, welche Programme wir für was in diesem Projekt benutzt haben (auch zum selber ausprobieren), gibt es diese (wahrscheinlich unvollständige) Seite: [Benutzte Programme](https://github.com/Byter64/Hans/wiki/Benutzte-Programme)

## Was ist das hier?
Insgesamt ist das hier ein Hobbyprojekt, das durch Lust und Laune herangewachsen ist. In kurz findet sich hier alles, worauf wir Lust hatten. Dazu gehören beispielsweise ein eigener Prozessor und ein eigener Assembler plus Linker. Als technische Grundlage dient uns das [ULX3S](https://github.com/ulx3s/ulx3s.github.io) (Variante 85F) FPGA Board (FPGA: ecp5).

Der Hans soll primär eine Videospielkonsole sein (Verwendbar ist er natürlich für vieles). Da wir ihn als Videospielkonsole gedacht haben, soll man eben auch genau das machen können: Videospiele. Zur Zeit ist dies nur in Assembly (oder in Binär lul) möglich. Du kannst also Videospiele für den Hans entwickeln. Hier muss ich dann auch mal die Frage klären: "Aber was ist daran besonders?". Naja, es ist alles sehr low-level und ziemlich unkompliziert im Vergleich zu z.B. Spielentwicklung für Windows. Auf unserem Hans gibt es kein Betriebssystem, was heißt, dass ein darauf laufendes Spiel die volle Kontrolle über den Hans hat (im Sinne von "mit großer Macht kommt große Verantwortung"). Es gibt des weiteren keine Engine, kein Framework und keine Bibliothek, die die Entwicklung unterstützen. Dafür aber eine (hoffentlich) ordentliche, ausführliche und verständliche Dokumentation. :)

Stand jetzt sind wir immer noch am weiterentwickeln. Wenn dich dieses Projekt reizt, und du gerne etwas beitragen möchtest, hau einfach mich (Discord: byter64) oder den Timo (Discord: t_i_mo) an. Wir sind offen für Leute, die eine Idee haben und diese umsetzen wollen, wir haben aber auch noch genug auf unserer Liste, dass auch ideenlose und lernfreudige Menschen hier einen Platz finden können. ;D

Was wir selber aktuell noch für Ideen haben, sind eine 2D GPU, Unterbrechungen (im Prozessor), Timer (im Prozessor), C Compiler, Pipelining und Hardware threading.