# Woche 20: Phylogenie

Python-Beispiele zum Skriptum *„Phylogenie: Stammbäume aus Sequenzen“* als Programmieraufgaben. Das Notebook ist in etwa
100 Minuten lösbar.

## Notebook

`bioinf_w20_phylogeny.ipynb`

| Teil | Thema | Funktion(en) | Skriptum |
|---|---|---|---|
| 1 | Von Sequenzen zu Abständen | `p_distance`, `jc69`, `distance_matrix` | 3 |
| 2 | Bäume als Text: Newick | `to_newick` | 2.3 |
| 3 | Ein Schritt Neighbor-Joining | `closest_pair`, `branch_lengths`, `join` | 4.2, 4.3 |
| 4 | Der ganze Baum | `neighbor_joining` | 4.4 |
| 5 | Mutationen zählen mit Fitch | `fitch`, `parsimony_score` | 5 |
| 6 | Stammbaum von sieben Primaten, Fragen | `count_unrooted_trees`, `most_parsimonious` | 6, 7 |
| Bonus | Wie sicher ist der Baum? | `bootstrap_sample` | 7.2 |

Die Klasse `Node` und die Funktionen zum Einlesen, Anzeigen und Vergleichen von Bäumen sind fertig vorgegeben.

## Daten (in diesem Ordner, abgerufen am 31.12.2026)

`primates_cytb.fasta` und `primates_cox2.fasta`: codierende Abschnitte der mitochondrialen Gene CYTB und COX2 aus NCBI RefSeq
(NC_012920.1, NC_001643.1, NC_001644.1, NC_011120.1, NC_002083.1, NC_002082.1, NC_005943.1)

## So arbeitest du

1. Notebook öffnen (Jupyter, VS Code oder Colab) und die Setup-Zelle ausführen. Fehlende Pakete (ipytest, pytest) werden dabei
   installiert. In Colab zusätzlich die beiden Datendateien hochladen.
2. Die Funktionsrümpfe mit `NotImplementedError` durch deine eigene Implementierung ersetzen.
3. Die Test-Zelle (`%%ipytest`) des jeweiligen Teils ausführen, bis alle Tests grün sind.

Der Code ist durchgehend englisch (Funktionen, Variablen, Ausgaben). Kommentare und Tipps, die beim Lernen helfen, sind deutsch.
