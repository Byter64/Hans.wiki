# Aufbau
Hans ist ein RISC (reduced instruction set computer). Alle Befehle sind 32-Bit lang und in drei grobe Kategorien unterteilt.

### Registerformat
Befehle in diesem Format haben zwei Quellregister und ein Zielregister. Es gibt keine Immediateoperanden.

### Immediateformat 
Befehle in diesem Format haben ein Quellregister und ein Zielregister. Zusätzlich hat es einen 16-Bit Immediate Operanden, der vorzeichenbehaftet ist.

### Jumpformat
Befehle in diesem Format haben keine Register. Sie bestehen nur aus einem 26-Bit großen Immediate Operanden, der vorzeichenbehaftet ist.

# Befehlsübersicht