Welcome to the ScriptStack wiki!

## Datentypen

| Typ     | Format / Basis              | Signifikanz (ca.) | Wertebereich (ca.)                 | Exakt als Integer bis |
|---------|------------------------------|-------------------|------------------------------------|------------------------|
| Char    | Unicode (UTF-16 Code Unit)   | –                 | 0 bis 65 535                       | –                      |
| Int     | 32-bit, signed               | –                 | -2 147 483 648 bis 2 147 483 647   | –                      |
| Float   | IEEE-754 binär32             | ~7 Dezimalstellen | 1.4e-45 bis 3.4e38                 | 16 777 216 (2²⁴)       |
| Double  | IEEE-754 binär64             | ~15–16 Stellen    | 5e-324 bis 1.8e308                 | 9 007 199 254 740 992 (2⁵³) |
| Decimal | Dezimal (128-bit, 96 Mantisse + Skala) | ~28–29 Stellen | ±7.9e28 (bis 28 Nachkommastellen) | –                      |
| String  | UTF-16 Text                  | –                 | (variabel)                         | –                      |
