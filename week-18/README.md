# Woche 18: Variant Calling

Python-Beispiele zum Skriptum *„Variant Calling“* als Programmieraufgaben. Das Notebook ist in etwa 100 Minuten lösbar.

## Notebook

`bioinf_w18_variant_calling.ipynb`

| Teil | Thema | Funktion(en) | Skriptum |
|---|---|---|---|
| 1 | Phred-Qualität und Pileup | `error_probability`, `build_pileup` | 3, 4.1 |
| 2 | Coverage | `mean_depth`, `breadth` | 3.3 |
| 3 | SNPs mit Schwellenwerten | `call_snps` | 5 |
| 4 | Konsenssequenz | `consensus` | 8.1 |
| 5 | Genotyp-Likelihoods | `genotype_likelihoods`, `call_genotype` | 6 |
| 6 | VCF, Messungen, Fragen | `vcf_line` | 8.2, 5.3 |
| Bonus | Strang-Test | `strand_support`, `is_strand_biased` | 7.1 |

Das Mapping der Reads (`map_reads`) ist fertig vorgegeben.

## Daten

Das Notebook findet beide Dateien selbst:

- `../phix.fa`: Genom des Phagen phiX174 (GenBank J02482.1), liegt im Hauptordner dieses Repositorys
- `ERR266411_1.every300th.fastq`: 2416 Reads mit je 100 Basen, jeder 300. Read der Datei `ERR266411_1.fastq.gz` aus dem European
  Nucleotide Archive (Projekt PRJEB1861, Illumina HiSeq 2000)

## So arbeitest du

1. Notebook öffnen (Jupyter, VS Code oder Colab) und die Setup-Zelle ausführen. Fehlende Pakete (ipytest, pytest) werden dabei
   installiert. In Colab zusätzlich die beiden Datendateien hochladen.
2. Die Funktionsrümpfe mit `NotImplementedError` durch deine eigene Implementierung ersetzen.
3. Die Test-Zelle (`%%ipytest`) des jeweiligen Teils ausführen, bis alle Tests grün sind.

Der Code ist durchgehend englisch (Funktionen, Variablen, Ausgaben). Kommentare und Tipps, die beim Lernen helfen, sind deutsch.
