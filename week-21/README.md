# Woche 21: Netzwerke in der Systembiologie

Python-Beispiele zum Skriptum *„Netzwerke, Systembiologie und Ausblick“* als Programmieraufgaben. Das Notebook ist in etwa
100 Minuten lösbar.

## Notebook

`bioinf_w21_netzwerke.ipynb`

| Teil | Thema | Funktion(en) | Skriptum |
|---|---|---|---|
| 1 | Graph und Grad | `build_graph`, `degrees` | 2 |
| 2 | Breitensuche | `bfs_distances`, `connected_components`, `shortest_path` | 3 |
| 3 | Betweenness | `count_shortest_paths`, `betweenness` | 4 |
| 4 | Dijkstra mit STRING-Werten | `build_cost_graph`, `dijkstra` | 5 |
| 5 | Sind Hubs essenziell? | `essential_by_degree` | 6 |
| 6 | Modell bewerten, Fragen | `evaluate` | 7 |
| Bonus | Betweenness nach Brandes | `fast_betweenness` | 4.4 |

## Daten

Die Dateien liegen in diesem Ordner. Sie wurden für den Kurs aufbereitet, die Quelle steht auch im Kopf jeder Datei.

| Datei | Inhalt | Quelle und Lizenz |
|---|---|---|
| `w21_yeast_y2h.tsv` | Hefenetz, direkte Bindungen (Yu et al. 2008) | BioGRID 5.0.264, MIT |
| `w21_yeast_apms.tsv` | Hefenetz, Proteinkomplexe (Krogan et al. 2006) | BioGRID 5.0.264, MIT |
| `w21_yeast_essential.tsv` | essenzielle Gene (Giaever et al. 2002) | Saccharomyces Genome Database, CC BY 4.0 |
| `w21_p53_string.tsv` | zehn menschliche Proteine rund um p53 | STRING 12.5, CC BY 4.0 |

Der Lizenztext zu den BioGRID-Daten steht in `LICENSE-BioGRID.txt`.

## So arbeitest du

1. Notebook öffnen (Jupyter, VS Code oder Colab) und die Setup-Zelle ausführen. Fehlende Pakete (ipytest, pytest, networkx) werden
   dabei installiert. In Colab zusätzlich die vier Datendateien hochladen.
2. Die Funktionsrümpfe mit `NotImplementedError` durch deine eigene Implementierung ersetzen.
3. Die Test-Zelle (`%%ipytest`) des jeweiligen Teils ausführen, bis alle Tests grün sind.

Der Code ist durchgehend englisch (Funktionen, Variablen, Ausgaben). Kommentare und Tipps, die beim Lernen helfen, sind deutsch.
