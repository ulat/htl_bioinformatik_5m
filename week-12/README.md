# Woche 12: Lokales Alignment mit Smith-Waterman und Seed-and-Extend

Python-Beispiele zum Skriptum *„Lokales Alignment: Smith-Waterman und Seed-and-Extend“* als Programmieraufgaben. Das
Notebook ist in etwa 100 Minuten lösbar.

## Notebook

`bioinf_w12_smith_waterman.ipynb`

| Teil | Thema | Funktion(en) | Skriptum |
|---|---|---|---|
| 1 | Die Smith-Waterman-Matrix | `sw_matrix` | 3 |
| 2 | Beste Zelle und Traceback | `best_cell`, `sw_traceback`, `smith_waterman` | 4 |
| 3 | Global gegen lokal: PAX6 bei Mensch und Fliege, Fragen | | 5 |
| 4 | Seeds finden | `find_seeds` | 6 |
| 5 | Seeds verlängern mit der X-Drop-Regel | `extend_seed` | 6 |
| 6 | 1000 Reads zuordnen und messen, Fragen | `seed_and_extend` | 6, 7 |
| Bonus | Zweitbestes Alignment, Smith-Waterman im Fenster | `second_best_local`, `refine_hit` | 5, 7 |

`needleman_wunsch` (Woche 11), `build_kmer_index` (Woche 8) und die Funktionen zum Einlesen der Daten sind fertig vorgegeben.

## Daten

- `pax6_proteins.fasta` (in diesem Ordner): PAX6 des Menschen und eyeless der Taufliege aus UniProt (P26367, O18381),
  abgerufen am 28.12.2026, Lizenz CC BY 4.0
- `phix.fa` und `ERR266411_1.first1000.fastq` liegen im Hauptordner des Repositorys und werden dort automatisch gefunden

## So arbeitest du

1. Notebook öffnen (Jupyter, VS Code oder Colab) und die Setup-Zelle ausführen. Fehlende Pakete (ipytest, pytest)
   werden dabei installiert. In Colab zusätzlich die drei Datendateien hochladen.
2. Die Funktionsrümpfe mit `NotImplementedError` durch deine eigene Implementierung ersetzen.
3. Die Test-Zelle (`%%ipytest`) des jeweiligen Teils ausführen, bis alle Tests grün sind.

Der Code ist durchgehend englisch (Funktionen, Variablen, Ausgaben). Kommentare und Tipps, die beim Lernen helfen, sind deutsch.
