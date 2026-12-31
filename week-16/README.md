# Woche 16: Genome Assembly mit Overlaps und Greedy

Python-Beispiele zum Skriptum *„Genome Assembly I: Overlaps, Superstrings und Greedy“* als Programmieraufgaben. Das Notebook ist
in etwa 100 Minuten lösbar.

## Notebook

`bioinf_w16_assembly.ipynb`

| Teil | Thema | Funktion(en) | Skriptum |
|---|---|---|---|
| 1 | Overlaps finden | `overlap` | 2 |
| 2 | Overlap-Graph | `overlap_graph` | 3 |
| 3 | Kürzester gemeinsamer Superstring | `merge_in_order`, `scs` | 4 |
| 4 | Greedy-Verfahren | `pick_max_overlap`, `greedy_scs` | 5 |
| 5 | Wiederholungen | `distinct_kmers` | 6 |
| 6 | Echte Reads aus phiX174, Fragen | `find_overlaps`, `choose_edges` | 7 |
| Bonus | N50 und Abdeckung | `n50` | 7.3 |

Die Funktion `assemble`, die aus den gewählten Kanten die Contigs abliest, ist fertig vorgegeben.

## Daten

Das Notebook verwendet zwei Dateien aus dem Hauptordner dieses Repositorys und findet sie dort selbst:

- `phix.fa`: Genom des Phagen phiX174 (GenBank J02482.1)
- `ERR266411_1.first1000.fastq`: 1000 Reads mit je 100 Basen

## So arbeitest du

1. Notebook öffnen (Jupyter, VS Code oder Colab) und die Setup-Zelle ausführen. Fehlende Pakete (ipytest, pytest) werden dabei
   installiert. In Colab zusätzlich die beiden Datendateien hochladen.
2. Die Funktionsrümpfe mit `NotImplementedError` durch deine eigene Implementierung ersetzen.
3. Die Test-Zelle (`%%ipytest`) des jeweiligen Teils ausführen, bis alle Tests grün sind.

Der Code ist durchgehend englisch (Funktionen, Variablen, Ausgaben). Kommentare und Tipps, die beim Lernen helfen, sind deutsch.
