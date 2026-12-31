# Woche 14: Burrows-Wheeler-Transformation und FM-Index

Python-Beispiele zum Skriptum *„Burrows-Wheeler-Transformation und FM-Index“* als Programmieraufgaben. Das Notebook ist in etwa
100 Minuten lösbar.

## Notebook

`bioinf_w14_fm_index.ipynb`

| Teil | Thema | Funktion(en) | Skriptum |
|---|---|---|---|
| 1 | Suffixarray und BWT | `suffix_array`, `bwt_from_sa` | 3 |
| 2 | LF-Mapping und Umkehrung | `first_rows`, `lf_mapping`, `inverse_bwt` | 4 |
| 3 | Rückwärtssuche | `occ_table`, `backward_search` | 5 |
| 4 | Stützstellen statt ganzer Tabelle | `make_checkpoints`, `occ_at` | 6.1 |
| 5 | Ausgedünntes Suffixarray | `sample_suffix_array`, `locate_row` | 6.2 |
| 6 | Echte Reads im phiX-Genom, Fragen | | 7 |
| Bonus | Suche mit Mismatches | `search_with_mismatches` | 7.3 |

Die Klasse `FMIndex`, die alle Funktionen zusammensetzt, ist fertig vorgegeben.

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
