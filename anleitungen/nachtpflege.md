# Nachtpflege und Widerspruchs-Check

Nachts liest eine lokale KI die Notizen und sagt mir, wo sie sich widersprechen. Sie ändert dabei nichts.

## Zeitplan

| Wann | Was |
|---|---|
| täglich 03:20 | Nachtpflege |
| täglich 03:35 | Widerspruchs-Check |
| sonntags 04:30 | Vorschläge |
| 05:30 | Container-Updates |
| am 1. des Monats 04:00 | Aufräumen der Ordnung |

## So findet sie Widersprüche

1. `bge-m3` hat zu jeder Notiz schon berechnet, worum es geht.
2. Daraus werden die fünf ähnlichsten Paare genommen.
3. `gemma4:e4b` prüft jedes Paar auf echte Widersprüche und veraltete Angaben.
4. Das Ergebnis ist eine Liste zum Abhaken. Ich entscheide, was stimmt.

Private Ordner, Archiv, Papierkorb und die Berichte selbst werden übersprungen.
