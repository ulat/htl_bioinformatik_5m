# Woche 17: De-Bruijn-Graphen und Long Reads

Python-Beispiele zum Skriptum *„De-Bruijn-Graphen und Long Reads“* als Programmieraufgaben. Das Notebook ist in etwa
100 Minuten lösbar.

## Notebook

`bioinf_w17_debruijn.ipynb`

| Teil | Thema | Funktion(en) | Skriptum |
|---|---|---|---|
| 1 | Vom Read zum Graphen | `kmers`, `build_graph` | 3 |
| 2 | Start des Eulerpfads | `degree_balance`, `find_start` | 4.1 |
| 3 | Eulerpfad nach Hierholzer | `eulerian_path`, `spell_path` | 4.2 |
| 4 | Experiment: Repeats und k, Fragen | | 5 |
| 5 | Lesefehler filtern | `count_kmers`, `solid_kmers` | 6 |
| 6 | Contigs | `extend_right`, `assemble_contigs` | 7.1 |
| 7 | N50 | `n50` | 7.2 |
| 8 | Echte Reads und Long Reads, Fragen | | 7.3 und 8 |
| Bonus | Tips abschneiden | `clip_tips` | 6.2 |

## Daten

Das Notebook verwendet drei Dateien aus dem Hauptordner dieses Repositorys und findet sie dort selbst:

- `phix.fa`: Genom des Phagen phiX174 (GenBank J02482.1)
- `lambda_virus.fa`: Genom des Phagen Lambda (RefSeq NC_001416.1)
- `ERR266411_1.first1000.fastq`: 1000 Reads mit je 100 Basen

## So arbeitest du

1. Notebook öffnen (Jupyter, VS Code oder Colab) und die Setup-Zelle ausführen. Fehlende Pakete (ipytest, pytest) werden dabei
   installiert. In Colab zusätzlich die drei Datendateien hochladen.
2. Die Funktionsrümpfe mit `NotImplementedError` durch deine eigene Implementierung ersetzen.
3. Die Test-Zelle (`%%ipytest`) des jeweiligen Teils ausführen, bis alle Tests grün sind.

Der Code ist durchgehend englisch (Funktionen, Variablen, Ausgaben). Kommentare und Tipps, die beim Lernen helfen, sind deutsch.
