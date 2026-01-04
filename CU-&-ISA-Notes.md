## Opcode
The Opcode has 3 fields: xx yyy zzz  

x: type indicator:
- 00: basic operations without variables
- 01: operations with vars
- 10: only the Move OP, Needs all the space for S and D (S and D might get moved to the secondary byte if we need the indicator for more ops)
- 11: Conditionals + ALU

y: standard variable (3bit)
- DDD: Output register for this operation
- SSS: Input register for this operation (may be s1 and s2)
- ALU-OP: Variable that determines the ALU Operation
- CCC: Variable that determines the Condition checked for

z: secondary indicator
- defines the operation
- can be vars (currently only ALU und MOV, because they need them for space saving reasons)

under the 00-type yyy and zzz are both only type-indicators

## CU

### CPU States

S_RESET:
Initialisiert die CPU nach einem Reset.
Setzt Program Counter, Register und Flags in einen definierten Startzustand.

S_FETCH_1:
Legt die Adresse des nächsten Befehls auf den Speicher.
Operation: PC -> MAR

S_FETCH_2:
Liest den Opcode aus dem Speicher.
Operation: RAM -> IR

S_DECODE
Dekodiert den Opcode im Instruction Register.
Bestimmt die auszuführende Instruktion und bereitet die Ausführung vor.

S_EXEC_N
Führt die Verschiedenen Schritte der Instruktion aus.

State-Übergang
Nach Abschluss der Instruktion wechselt die CPU zurück zu
S_FETCH_1, um den nächsten Befehl zu laden.



