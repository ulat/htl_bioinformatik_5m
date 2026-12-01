# Woche 09: Approximatives Matching und das Schubfachprinzip

Python-Beispiele zum Skriptum *„Approximatives Matching und das Schubfachprinzip“* als Programmieraufgaben. Das
Notebook ergänzt die Übung Ü3 (FASTQ-Qualität) und ist in etwa 100 Minuten lösbar.

## Notebook

`bioinf_w09_approx.ipynb`

| Teil | Thema | Funktion(en) | Skriptum |
|---|---|---|---|
| 1 | Schubfachprinzip, Beispiele vom Arbeitsblatt | `max_in_fullest_box`, `objects_needed` | 5 |
| 2 | Hamming-Distanz | `hamming_distance` | 3.2 |
| 3 | Naive Suche mit Mismatches | `naive_hamming` | 4 |
| 4 | Edits in einem Alignment zählen | `count_edits` | 3.1, 3.3 |
| 5 | Muster in k + 1 Teile zerlegen | `partition` | 6.2 |
| 6 | Teile exakt suchen, Kandidaten verifizieren | `pigeonhole_match` | 6.3, 6.4 |
| 7 | Messungen an phiX174 und SRR835775 und Fragen | | 7.2, 8.3 |
| Bonus | Beide Stränge durchsuchen | `count_reads_found` | 2.1, 7.2 |

Die Werkzeuge aus Woche 6 bis 8 (`read_genome`, `read_fastq`, `reverse_complement`, `naive`, `build_kmer_index`) sind
fertig vorgegeben. Zum Vergleich eignet sich das Kursnotebook `2.03_ApproximateMatching.ipynb` im Hauptordner.

## Daten

Das Notebook verwendet `phix.fa`, `ERR266411_1.first1000.fastq` und `SRR835775_1.first1000.fastq`. Alle drei liegen im
Hauptordner dieses Repositorys und werden automatisch gefunden (gesucht wird im Notebook-Ordner, in `daten/`, in
`../daten/` und in `..`).

## So arbeitest du

1. Notebook öffnen (Jupyter, VS Code oder Colab) und die Setup-Zelle ausführen. Fehlende Pakete (ipytest, pytest)
   werden dabei installiert.
2. Die Funktionsrümpfe mit `NotImplementedError` durch deine eigene Implementierung ersetzen.
3. Die Test-Zelle (`%%ipytest`) des jeweiligen Teils ausführen, bis alle Tests grün sind.

Der Code ist durchgehend englisch (Funktionen, Variablen, Ausgaben). Kommentare und Tipps, die beim Lernen helfen, sind deutsch.
