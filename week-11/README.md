# Woche 11: Globales Alignment mit Needleman-Wunsch

Python-Beispiele zum Skriptum *„Globales Alignment: der Needleman-Wunsch-Algorithmus“* als Programmieraufgaben. Das
Notebook ist in etwa 100 Minuten lösbar.

## Notebook

`bioinf_w11_needleman_wunsch.ipynb`

| Teil | Thema | Funktion(en) | Skriptum |
|---|---|---|---|
| 1 | Ein Alignment bewerten | `alignment_score`, `percent_identity` | 3 |
| 2 | Die Needleman-Wunsch-Matrix | `nw_matrix` | 4 |
| 3 | Traceback | `nw_traceback` | 5 |
| 4 | Alles zusammen | `needleman_wunsch` | 5 |
| 5 | Score-Schemata vergleichen, Fragen | | 6 |
| 6 | Zufallstest von 1970 nachrechnen | `shuffled_scores`, `z_score` | 7 |
| Bonus | Optimale Alignments zählen, weniger Speicher | `count_optimal_alignments`, `nw_score_two_rows` | 5.2, 8.2 |

`ScoreScheme`, `AlignmentResult`, `read_fasta` und `edit_distance` (Woche 10) sind fertig vorgegeben. Zum Vergleich eignet
sich das Kursnotebook `3.02_GlobalAlignment.ipynb` im Hauptordner.

## Daten

`nw1970_proteins.fasta` liegt in diesem Ordner: fünf Proteinsequenzen aus UniProt (P68871, P02185, P69905, P61823, P00698;
ohne Start-Methionin bzw. Signalpeptid), abgerufen am 28.12.2026, Lizenz CC BY 4.0.

## So arbeitest du

1. Notebook öffnen (Jupyter, VS Code oder Colab) und die Setup-Zelle ausführen. Fehlende Pakete (ipytest, pytest)
   werden dabei installiert. In Colab zusätzlich `nw1970_proteins.fasta` hochladen.
2. Die Funktionsrümpfe mit `NotImplementedError` durch deine eigene Implementierung ersetzen.
3. Die Test-Zelle (`%%ipytest`) des jeweiligen Teils ausführen, bis alle Tests grün sind.

Der Code ist durchgehend englisch (Funktionen, Variablen, Ausgaben). Kommentare und Tipps, die beim Lernen helfen, sind deutsch.
