# Woche 19: Hidden-Markov-Modelle

Python-Beispiele zum Skriptum *„Hidden-Markov-Modelle“* als Programmieraufgaben. Das Notebook ist in etwa 100 Minuten
lösbar.

## Notebook

`bioinf_w19_hmm.ipynb`

| Teil | Thema | Funktion(en) | Skriptum |
|---|---|---|---|
| 1 | Pfade und der log-space | `logsumexp`, `path_logprob` | 3, 4 |
| 2 | Der wahrscheinlichste Pfad | `viterbi` | 5 |
| 3 | Über alle Pfade summieren | `forward`, `total_logprob` | 6 |
| 4 | Backward und Posterior | `backward`, `posterior` | 7 |
| 5 | Ein Modell aus Daten schätzen | `train` | 8.1, 8.2 |
| 6 | Längen modellieren | `expand_labels` | 8.3 |
| Bonus | Posterior-Decodierung | `posterior_labels` | 7.2 |

Die Teile 1 bis 4 rechnen mit dem Spleißstellen-Modell aus Eddy (2004) und reproduzieren dessen veröffentlichte Werte
(−41,22 und die Posterior-Anteile 46 % und 28 %). Ab Teil 5 geht es um echte Daten: ein Modell für
Transmembranhelices, geschätzt aus annotierten Proteinsequenzen.

## Daten

`w19_membrane_proteins.tsv` liegt im selben Ordner und wird vom Notebook selbst gefunden. Die Datei enthält
125 Einträge aus UniProtKB/Swiss-Prot (Release 2026_04, CC BY 4.0) mit experimentell belegten Transmembranregionen:
Accession, Name, `split` (train / test / demo), Sequenz und eine gleich lange Etikettenzeile mit `M` für „in der
Membran“ und `O` für alles andere.

## So arbeitest du

1. Notebook öffnen (Jupyter, VS Code oder Colab) und die Setup-Zelle ausführen. Fehlende Pakete (ipytest, pytest)
   werden dabei installiert. In Colab zusätzlich die Datendatei hochladen.
2. Die Funktionsrümpfe mit `NotImplementedError` durch deine eigene Implementierung ersetzen.
3. Die Test-Zelle (`%%ipytest`) des jeweiligen Teils ausführen, bis alle Tests grün sind (31 Tests insgesamt).

Der Code ist durchgehend englisch (Funktionen, Variablen, Ausgaben). Kommentare und Tipps, die beim Lernen helfen,
sind deutsch.
