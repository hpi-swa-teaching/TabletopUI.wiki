1. Methodenaufbau:
```
 1.   Methodennamen mit Parameter 
        -> Dabei immer Präfix [a|an] für Parameter wie zB. aString, anObject
 2-n. Kommentar
 n+1. Zeile leerlassen
 n+2. Methodencode
```

2. Letzte Zeile einer Funktion mit keinem Punkt. 

3. Konstruktor auf Klassenseite setzt nur die Parameter, welche übergeben werden. 

4. Initialize der Variablen stets in der initialize-Methode der Klasse (möglichst lazy init vermeiden). 

5. Hardgecodede Daten als Konstanten wenn möglich auf Instanz-, sonst auf Klassenseite / Klassenmethoden.

6. Konstruktoren nicht mit `with:with:with:` sondern `withPosition: aPoint name: aString` etc.

7. Keine Datentypen in Methodennamen 

8. Bei Cascades folgender Aufbau (Methoden in extra Zeilen und eins eingerückt):
```
objekt
    methode1;
    methode2
```

9. Cascades immer wenn nötig benutzen 

10. Bei Blöcken keine Leerzeichen zwischen Blockinhalt und Blockklammern. 

11. In Schleifen haben Variablen auch die Vorsilbe “a” oder “an” (wie in Parametern) \
 Bsp: `self submorphs do: [:aMorph | …]` und nicht `self submorphs do: [:morph | …]` 

12. Klammern bei Code über mehrere Zeilen wie folgt: (Smalltalk-style brackets)

```
self submorphs do: [:aMorph |
    code]
```

13. Leerzeile zwischen super und eigentlichem Code: 
```
super initialize.

code
```

14. Leerzeile vor dem Return und Leerzeichen nach dem `^`-Zeichen 

15. Leerzeichen bei Punkten: `(10 @ 5) `

16. False / True-Statements:
```
(expression) ifTrue: [
    code]
ifFalse: [
    code]
```

17. logische and-and-Verknüpfungen:
```
(expression) and: [
    expression] and: [
    expression]
```
18.
a. Methodenbenennung mit einem Parameter
```
insertAt: aPoint
```
b. Methodenbenennung mit mehr als einem Parameter
```
insertTile: aTile atPosition: aPoint
```
