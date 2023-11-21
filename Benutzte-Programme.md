# Programmierung

## Visual Studio Code

[Visual Studio Code](https://code.visualstudio.com/) eignet sich hervorragend zum Verfassen von Verilog-Code und bietet Erweiterungen, die die Syntax effektiv hervorheben.

## IceStudio

[Icestudio](https://icestudio.io/) ist eine grafische Entwicklungsumgebung für die FPGA-Programmierung, die auch den ULX3S unterstützt. Icestudio ermöglicht das schnelle Erstellen von Schaltplänen und kann Verilog-Bausteine generieren.

# Simulation

Nachdem ein Modul mit Testbench geschrieben wurde, ist die Simulation ein wesentlicher Schritt. Hierfür werden zwei Programme benötigt:

## Icarus Verilog

[Iverilog](https://github.com/steveicarus/iverilog) ist ein Simulationsprogramm für Schaltungen. Das Programm kann von GitHub heruntergeladen und selbst kompiliert oder eine bereits kompilierte Version von [dieser Quelle](https://bleyer.org/icarus/) bezogen werden.
Um eine Testbench zu simulieren, wechselt man in der Kommandozeile in das Verzeichnis der Testbench und gibt den Befehl ein:
 ```iverilog Dateiname.v```
Dadurch wird die Datei "a.out" erzeugt, welche die Simulation repräsentiert. Anschließend führt man den Befehl aus:
```vvp a.out```
um die Simulation zu starten. Falls "print"-Befehle im Verilog-Code verwendet wurden, werden die entsprechenden Ausgaben nun in der Konsole angezeigt.

## GTKWave
[GTKWave](https://gtkwave.sourceforge.net/) ist ein leistungsstarkes Werkzeug zur Analyse und Visualisierung von Simulationsergebnissen. Nachdem die Simulation mit Icarus Verilog abgeschlossen ist, kann man GTKWave verwenden, um die Ergebnisse grafisch darzustellen. Hierzu gibt man den Befehl ein: 
```gtkwave dump.vcd```
oder öffnet die Datei über GTKWave. Man kann dann Wellenformen, Signale und andere relevante Informationen analysieren und visualisieren, was besonders hilfreich bei der Fehlersuche und Optimierung von Schaltungen ist.

# FPGA-Entwicklung
## Yosys

[Yosys](https://github.com/YosysHQ/yosys) ist ein leistungsstarkes Open-Source-Werkzeug für die Synthese und Verifikation von Schaltungen. Die neueste Release-Version kann einfach von GitHub heruntergeladen werden.

## OSS-CAD-Suite

Die [OSS-CAD-Suite](https://github.com/YosysHQ/oss-cad-suite-build/releases) bietet eine umfassende Sammlung von Open-Source-Werkzeugen für den Entwurf und die Simulation von Schaltungen. Die Suite kann ebenfalls bequem von der GitHub-Seite heruntergeladen werden.

## ulx3s_v20.lpf

Die Datei "[ulx3s_v20.lpf](https://github.com/ulx3s/blink/blob/main/ulx3s_v20.lpf)" ist eine Constraint-Datei, die speziell für das ULX3S FPGA-Board entwickelt wurde. Constraint-Dateien definieren die physikalischen und elektrischen Eigenschaften der Ziel-Hardware, wie Pin-Mappings und Timing-Informationen. Die Anpassung dieser Datei ist entscheidend, um sicherzustellen, dass der entwickelte FPGA-Code optimal auf dem ULX3S-Board implementiert wird. Durch Modifikationen in dieser Constraint-Datei kann man die Zuordnung von Signalen zu bestimmten Pins steuern und sicherstellen, dass das Design den Hardwareanforderungen entspricht.

## Laden von Verilog-Projekten auf ULX3S

1. Die Datei "Start.bat" von der OSS-CAD-Suite ausführen.
2. Zum Ordner mit dem Topmodul navigieren (`cd Dateipfad`).
3. Yosys starten:
    
    a. Topmodul einlesen: ```yosys```

    b. Synthetisieren als JSON: ```read_verilog Datei.v, synth_ecp5 -json Ausgabe.json```

    c. Yosys beenden: ```exit```

4. Placen und Routen mit nextpnr: ```nextpnr-ecp5 --85k --json Ausgabe.json --lpf ulx3s_v20.lpf --textcfg ulx3s_out.config```
5. Bitstream generieren mit ecppack: ```ecppack ulx3s_out.config ulx3s.bit```
6. Bitstream auf FPGA laden mit fujprog, entweder:

    a. In SRAM laden: ```fujprog ulx3s.bit```

    b. In Flash laden: ```fujprog -j flash ulx3s.bit```

Wichtig: Die Datei "ulx3s_v20.lpf" muss im Ordner liegen, in dem nextpnr ausgeführt wird.