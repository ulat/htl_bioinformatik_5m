# Woche 13: Protein-Alignment mit BLOSUM62 und affinen Lückenkosten

Python-Beispiele zum Skriptum *„Protein-Alignment: BLOSUM62 und affine Lückenkosten“* als Programmieraufgaben. Das Notebook ist
in etwa 100 Minuten lösbar.

## Notebook

`bioinf_w13_gotoh.ipynb`

| Teil | Thema | Funktion(en) | Skriptum |
|---|---|---|---|
| 1 | BLOSUM62 einlesen und verstehen | `parse_matrix`, `log_odds_score` | 3 |
| 2 | Lückenkosten: linear oder affin | `gap_cost`, `alignment_score` | 4 |
| 3 | Drei Matrizen nach Gotoh | `gotoh_matrices` | 5 |
| 4 | Traceback mit drei Zuständen | `gotoh_align` | 6 |
| 5 | Hämoglobin und zwei Formen von PAX6, Fragen | | 4, 7 |
| 6 | Protein oder DNA, Messung und Fragen | `local_affine_score` | 2, 7 |
| Bonus | Paare in einem Block zählen | `pair_counts`, `block_score` | 3 |

Die Funktionen zum Einlesen und Anzeigen sind fertig vorgegeben.

## Daten (in diesem Ordner, abgerufen am 28.12.2026)

- `BLOSUM62.txt`: Matrixdatei des NCBI (ftp.ncbi.nlm.nih.gov/blast/matrices)
- `w13_proteins.fasta`: Hämoglobin α und β, Myoglobin und zwei Isoformen von PAX6, jeweils Mensch, aus UniProt (P69905, P68871,
  P02144, P26367-1, P26367-2), Lizenz CC BY 4.0
- `w13_globin_cds.fasta`: codierende Abschnitte der RefSeq-Einträge NM_000518.5 (HBB) und NM_005368.3 (MB)

## So arbeitest du

1. Notebook öffnen (Jupyter, VS Code oder Colab) und die Setup-Zelle ausführen. Fehlende Pakete (ipytest, pytest) werden dabei
   installiert. In Colab zusätzlich die drei Datendateien hochladen.
2. Die Funktionsrümpfe mit `NotImplementedError` durch deine eigene Implementierung ersetzen.
3. Die Test-Zelle (`%%ipytest`) des jeweiligen Teils ausführen, bis alle Tests grün sind.

Der Code ist durchgehend englisch (Funktionen, Variablen, Ausgaben). Kommentare und Tipps, die beim Lernen helfen, sind deutsch.
