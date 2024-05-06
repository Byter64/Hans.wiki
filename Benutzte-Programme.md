# Software-Werkzeuge für die FPGA-Entwicklung

## Verilog-Editoren

* [Visual Studio Code](https://code.visualstudio.com/): Mit Syntaxhervorhebung und Erweiterungen für Verilog.
* [Icestudio](https://icestudio.io/): Grafische Entwicklungsumgebung mit Schaltplaneditor und Verilog-Codegenerierung.

# Simulation

* [Icarus Iverilog](https://github.com/steveicarus/iverilog): Simuliert Verilog-Schaltungen. [Quelle](https://bleyer.org/icarus/)
* [GTKWave](https://gtkwave.sourceforge.net/): Visualisiert Simulationsergebnisse in Form von Wellenformen.

# Synthese und Platzierung

* [Yosys](https://github.com/YosysHQ/yosys) Open-Source-Werkzeug für Synthese und Verifikation.

* [OSS-CAD-Suite](https://github.com/YosysHQ/oss-cad-suite-build/releases) Umfassende Sammlung von Open-Source-Werkzeugen für den FPGA-Entwurf.

* **nextpnr:** Platzier- und Routing-Tool. (Teil von OSS CAD Suite)

* **ecppack:** Generiert Bitstreams aus FPGA-Designs. (Teil von OSS CAD Suite)

# Weitere Tools

* [ulx3s_v20.lpf](https://github.com/ulx3s/blink/blob/main/ulx3s_v20.lpf): Constraint-Datei für das ULX3S-Board.

* **fujprog:** Lädt Bitstreams auf das ULX3S-Board (Teil von OSS CAD Suite)

* [HxD](https://mh-nexus.de/en/hxd/): Kann Speichermedien auf direkter Ebene öffnen und beschreiben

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

```TEXT BEARBEITET DURCH CHATGPT``` 