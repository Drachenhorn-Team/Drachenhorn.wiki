# Formeln

## Variablen

Variablen können über den jeweiligen Schlüssel (Key) angesprochen werden.

z.B.

Mut (Key: MU): 12    ➡️   `[MU]`  -> 5

## Konstanten

Konstanten können einfach über Klartext angesprochen Werten.

z.B.  pi ➡️ π

## Befehle

### Eigene Befehle

| Befehl                     | Funktion                                              |
|:--------------------------:|:----------------------------------------------------- |
| `random()`                 | Erstellt eine Zufallszahl zwischen 0 und 1            |
| `random(*Wert1*)`          | Erstellt eine Zufallszahl zwischen 0 und *Wert1*      |
| `random(*Wert1*, *Wert2*)` | Erstellt eine Zufallszahl zwischen *Wert1* und *Wert2*|

### Befehle aus NCalc

| Befehl                     | Funktion                                      |
|:--------------------------:|:--------------------------------------------- |
| *Wert1*+*Wert2*            | Addiert *Wert1* und *Wert2*                   |
| *Wert1*-*Wert2*            | Subtrahiert *Wert1* und *Wert2*               |
| *Wert1*\**Wert2*           | Multipliziert *Wert1* und *Wert2*             |
| *Wert1*/*Wert2*            | Dividiert *Wert1* und *Wert2*                 |
| `Abs(*Wert*)`              | Betrag von *Wert*                             |
| `Sin(*Wert*)`              | Sinus von *Wert*                              |
| `Asin(*Wert*)`             | Arkussinus von *Wert*                         |
| `Sinh(*Wert*)`             | Berechnet den Sinus-Hyperbolicus von *Wert*   |
| `Cos(*Wert*)`              | Cosinus von *Wert*                            |
| `Acos(*Wert*)`             | Arkuskosinus von *Wert*                       |
| `Cosh(*Wert*)`             | Berechnet den Cosinus-Hyperbolicus von *Wert* |
| `Tan(*Wert*)`              | Tangens von *Wert*                            |
| `Atan(*Wert*)`             | Arkustangens von *Wert*                       |
| `Tanh(*Wert*)`             | Berechnet den Tangens-Hyperbolicus von *Wert* |
| `BigMul(*Wert1*,*Wert2*)`  | Produkt zweier sehr großer Zahlen             |
| `Ceiling(*Wert*)`          | *Wert* aufrunden                              |
| `Floor(*Wert*)`            | *Wert* abrunden                               |
| `Round(*Wert*)`            | Rundet *Wert* nach Rundungsregeln             |
| `Exp(*Wert*)`              | e^*Wert*                                      |
| `Log(*Wert*)`              | Natürlicher Logarithmus von *Wert*            |
| `Max(*Wert1*,*Wert2*)`     | Gibt den größeren Wert der Werte zurück       |
| `Min(*Wert1*,*Wert2*)`     | Gibt den kleineren Wert der Werte zurück      |
| `Pow(*Basis*, *Potenz*)`   | Berechnet: *Basis*^*Potenz*                   |
| `Sign(*Wert*)`             | Gibt das Vorzeichen der Zahl zurück (-1,0,1)  |
| `Sqrt(*Wert*)`             | Berechnet die Quadratwurzel von *Wert*        |
| `Turncate(*Wert*)`         | Gibt den ganzzahligen Teil von *Wert* zurück  |


_Genauere Beschreibung: [hier](https://msdn.microsoft.com/de-de/library/system.math_methods(v=vs.110).aspx)_