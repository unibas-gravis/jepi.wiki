## XML Konstruktionsfehler:

| code | meaning |
| ---- | ------- |
| 1 | Methoden und Klassen sind gemischt vorhanden |
| 2 | Kein Teacher Element vorhanden -> Notwendig bei Operation 'compare' |
| 3 | Keine passende ParamGroup des Teachers gefunden (keine passenden ids) |
| 4 | Keine passende Params des Teachers gefunden (keine passenden ids) |
| 5 | Anzahl der Params passen nicht mit den Params im Methodenkopf zusammen |
| 6 | Kein Action-Element gefunden |
| 7 | Keine Code-Elemente gefunden |

## Inhaltliche Fehler:

| code | meaning |
| ---- | ------- |
| 51 | TooManyMethodsException Es wurden mehr als eine Methode uebergeben |
| 52 | Die Methode enthaelt sicherheitskritische Methoden |
| 53 | Die Methode hat den Rueckgabetype void und kann deshalb keine Ergebnisse zuruckgeben bzw verglichen werden |


## Kritische Fehler:

| code | meaning |
| ---- | ------- |
| 100 | Unbekannter Fehler/Exception hatte keine getMessage() |
| 101 | Keine XML uebergeben |
| 102 | Es konnte keine RueckgabeXML erstellt werden |
| 103 | InputStream konnte nicht ausgelesen werden |
| 104 | Client liegt nicht im localhost-Adressbereich |
| 105 | Thread hat eine zu lange Laufzeit(Timeout) |