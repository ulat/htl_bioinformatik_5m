# Woche 10: Editierdistanz und dynamische Programmierung

Python-Beispiele zum Skriptum *„Editierdistanz und dynamische Programmierung“* als Programmieraufgaben. Das Notebook
ergänzt die Übung Ü4 (naive exakte Suche) und ist in etwa 100 Minuten lösbar.

## Notebook

`bioinf_w10_editdist.ipynb`

| Teil | Thema | Funktion(en) | Skriptum |
|---|---|---|---|
| 1 | Rekursion mit drei Fällen | `edit_distance_recursive` | 3 |
| 2 | DP-Matrix füllen | `edit_distance_matrix`, `edit_distance` | 4 |
| 3 | Traceback zum Alignment | `traceback` | 5 |
| 4 | Approximatives Matching (erste Zeile 0, Minimum, Traceback) | `approximate_match_matrix`, `best_match_ends`, `match_start` | 6 |
| 5 | Gewichtete Kosten mit Langmeads Straf-Matrix | `global_alignment_cost` | 7.2 |
| 6 | Messungen: Aufrufe zählen, Laufzeiten, ein Read gegen phiX174 | | 8.1 |
| 7 | Fragen | | 3 bis 8 |
| Bonus | Schubfachprinzip mit Edit-Verifikation | `verify_edits` | 6.3, 8.2 |

Die Werkzeuge aus Woche 6 bis 9 (`read_genome`, `read_fastq`, `reverse_complement`, `hamming_distance`, `count_edits`,
`partition`, `build_kmer_index`) sind fertig vorgegeben. Zum Vergleich eignen sich die Kursnotebooks
`3.01_EditDistanceDP.ipynb` und `3.02_GlobalAlignment.ipynb` im Hauptordner.

## Daten

Das Notebook verwendet `phix.fa` und `ERR266411_1.first1000.fastq`. Beide liegen im Hauptordner dieses Repositorys und
werden automatisch gefunden (gesucht wird im Notebook-Ordner, in `daten/`, in `../daten/` und in `..`).

## So arbeitest du

1. Notebook öffnen (Jupyter, VS Code oder Colab) und die Setup-Zelle ausführen. Fehlende Pakete (ipytest, pytest)
   werden dabei installiert.
2. Die Funktionsrümpfe mit `NotImplementedError` durch deine eigene Implementierung ersetzen.
3. Die Test-Zelle (`%%ipytest`) des jeweiligen Teils ausführen, bis alle Tests grün sind.

Der Code ist durchgehend englisch (Funktionen, Variablen, Ausgaben). Kommentare und Tipps, die beim Lernen helfen, sind deutsch.
