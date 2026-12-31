# Woche 15: Read Mapping mit k-mer-Index

Python-Beispiele zum Skriptum *„Read Mapping mit k-mer-Index“* als Programmieraufgaben. Am Ende hast du einen kleinen Read-Mapper,
der echte Reads zuordnet und das Ergebnis im SAM-Format schreibt. Das Notebook ist in etwa 100 Minuten lösbar.

## Notebook

`bioinf_w15_read_mapper.ipynb`

| Teil | Thema | Funktion(en) | Skriptum |
|---|---|---|---|
| 1 | Seeds ziehen | `extract_seeds` | 3.1 |
| 2 | Seeds abstimmen lassen | `count_votes` | 3.2 |
| 3 | Kandidaten prüfen | `verify_candidates` | 4.1 |
| 4 | Beide Stränge | `map_read` | 4.2 |
| 5 | Mapping-Qualität | `mismatch_quality`, `mapping_quality` | 5 |
| 6 | SAM-Zeile | `sam_line` | 6 |
| 7 | Messungen, Fragen | | 7 |
| Bonus | Read mit Lücke | `single_indel_cigar` | 4.3 |

Der k-mer-Index aus Woche 8 und die Hamming-Distanz aus Woche 9 sind fertig vorgegeben.

## Daten

Das Notebook verwendet zwei Dateien aus dem Hauptordner dieses Repositorys und findet sie dort selbst:

- `phix.fa`: Genom des Phagen phiX174 (GenBank J02482.1)
- `ERR266411_1.first1000.fastq`: 1000 Reads mit je 100 Basen

Es schreibt die Datei `phix_reads.sam` in den Ordner, in dem es läuft.

## So arbeitest du

1. Notebook öffnen (Jupyter, VS Code oder Colab) und die Setup-Zelle ausführen. Fehlende Pakete (ipytest, pytest) werden dabei
   installiert. In Colab zusätzlich die beiden Datendateien hochladen.
2. Die Funktionsrümpfe mit `NotImplementedError` durch deine eigene Implementierung ersetzen.
3. Die Test-Zelle (`%%ipytest`) des jeweiligen Teils ausführen, bis alle Tests grün sind.

Der Code ist durchgehend englisch (Funktionen, Variablen, Ausgaben). Kommentare und Tipps, die beim Lernen helfen, sind deutsch.
