# Sicherung auf USB, mit Rückspieltest

Eine Sicherung, die nie zurückgespielt wurde, ist nur eine Hoffnung. Deshalb prüft sich diese nach jedem Lauf selbst.

## Ablauf

- Ein systemd-Timer startet sonntags um 04:10.
- Es entsteht ein Archiv auf der USB-Platte: `Gehirn_JJJJ-MM-TT_HHMM.tar.gz`.
- Die neuesten acht bleiben liegen, das sind etwa zwei Monate.
- Danach wird das Archiv in einen Testordner entpackt und jede Datei per Prüfsumme mit dem Original verglichen.
- Das Ergebnis steht in `letzter_stand.txt`, Fehler im Protokoll.

## Zurückholen

In einen eigenen Ordner entpacken, vergleichen, erst dann zurückkopieren.

## Tipp

Lege zusätzlich eine Kopie an einem anderen Ort ab. Eine USB-Platte neben dem NAS hilft nicht bei Feuer oder Diebstahl.
