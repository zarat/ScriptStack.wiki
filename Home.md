# Work in progress

Scriptstack ist eine virtuelle Laufzeitumgebung bestehend aus einem Lexer, einem Parser und einem Interpreter. 

- Multithreading - Funktionen können paravirtualisiert im Hintergrund laufen während der Hauptthread weiterarbeitet.
- Concurrency - Mehrere Instanzen können mit einem gemeinsamen Semaphor an den selben Daten arbeiten (Variable Locking).
- Debugging - Instruktionen können einzeln ausgeführt, Breakpoints frei gesetzt und das Laufzeitverhalten präzise analysiert werden.

ScriptStack verwendet keinen klassischen AST, der Parser emittiert eine lineare Liste von Instruktionen. Ist eine Funktion mit dem Namen "main" vorhanden wird die Adresse der ersten Instruktion dieser Funktion als Einstiegspunkt definiert. Man kann auch jede andere Funktion als Einstiegspunkt wählen muss diese dann aber explizit aufrufen. "main" wird automatisch aufgerufen.

![alt](https://i.ibb.co/YBffKvgm/bytecode.png)

Für jede Funktion wird ein eigener FunctionFrame erstellt in dem lokale Variablen gehalten werden. Während der Evaluation werden temporäre Variablen in Form von "[FunctionFrame:Index]" Slots alloziert. Beim Verlassen eines FunctionFrames werden diese Slots wieder freigegeben.

Es gibt 3 Arten von Speicher

- Lokale Variablen - Variablen die innerhalb von Funktionen deklariert werden sind auch nur innerhalb dieser Funktion erreichbar. Zugriff auf lokale Variablen via `Interpreter.LocalMemory`.
- Script Variablen - Variablen die am Beginn eines Script (außerhalb von Funktionen) deklariert werden sind von jeder Funktion im Script aus erreichbar. Zugriff auf Script Variablen via `Script.ScriptMemory`.
- Globale Variablen - Script Variablen die mit dem Keyword `shared` statt `var` deklariert werden sind "global" und von allen laufenden Scripten aus erreichbar. Zugriff auf globale Variablen via `Manager.GlobalMemory`.

## Datentypen

| Typ     | Format / Basis              | Signifikanz (ca.) | Wertebereich (ca.)            |     
|---------|------------------------------|-------------------|------------------------------------|
| Char    | Unicode (UTF-16 Code Unit)   | –                 | 0 bis 65 535                       |
| Int     | 32-bit, signed               | –                 | -2 147 483 648 bis 2 147 483 647   |
| Single  | IEEE-754 binär32             | ~7 Dezimalstellen | 1.4e-45 bis 3.4e38                 |
| Double  | IEEE-754 binär64             | ~15–16 Stellen    | 5e-324 bis 1.8e308                 |
| Decimal | Dezimal (128-bit, 96 Mantisse + Skala) | ~28–29 Stellen | ±7.9e28 (bis 28 Nachkommastellen) |
| String  | UTF-16 Text                  | –                 | (variabel)                         | 

## Syntax

### Variablen

Variablen werden i.d.R mit dem keyword `var` deklariert. Globale Variablen werden mit `shared` deklariert. Außerhalb von Funktionen kann Variablen kein Wert zugewiesen werden!
```Javascript
var scriptVariable;
shared globalVariable;
var other = 1; // Globalen und Script-Variablen darf außerhalb von Funktionen kein Wert zugewiesen werden

function main() {

    var localVariable = 1;

    globalVariable = scriptVariable * 2;

}
```

## Bitwise Operations

| Operator | Operation | Beispiel |
|----------|-----------|----------|
|&|BITWISE AND| var x = 1010b; <br> x &= 10b; <br> 10 |
|\||BITWISE OR| var x = 1010b; <br> x \|= 10b; <br> 1010 |
|^|BITWISE XOR| var x = 1010b; <br> x ^= 10b; <br> 1000 |
|~|BITWISE NOT| var x = 1010b; <br> x = ~x; <br> 11111111111111111111111111111101 |
|<<|SHIFT LEFT| var x = 1010b; <br> x << 1; <br> 10100 |
|>>|SHIFT RIGHT| var x = 1010b; <br> x >> 1; <br> 101 |