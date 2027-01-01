# Sequence Database Search and Interpretation Using NCBI BLAST

## 1. Project Title
Sequence Database Search and Interpretation Using NCBI BLAST.

## 2. Introduction
Bioinformatics combines biology and computational methods to analyse biological data. Sequence comparison helps researchers identify similarities between DNA sequences. NCBI BLAST compares a query sequence with sequences stored in public databases.

## 3. Objective
- Search a DNA sequence against a public nucleotide database.
- Record the BLAST search settings.
- Identify the closest matching sequences.
- Interpret query coverage, percentage identity and E-value.
- Prepare an annotation table of the best matches.

## 4. Database Used
- Database: `rRNA_typestrains/16S ribosomal_RNA` (as displayed in the BLAST results)
- Tool: NCBI BLAST
- Program: BLASTN
- Query accession: `NR_024570.1`
- Query: *Escherichia coli* strain U 5/41 16S ribosomal RNA
- Query length: 1450 bp

## 5. BLAST Search Method
1. Open the NCBI Nucleotide BLAST page.
2. Enter `NR_024570.1` in the query box.
3. Select the rRNA/ITS database option and the 16S ribosomal RNA database shown in the results.
4. Use BLASTN with the highly similar sequences (megablast) option.
5. Submit the search using the BLAST button.
6. Review the significant alignments and record the top matches.

## 6. Search Parameters
| Parameter | Value |
|---|---|
| Program | BLASTN |
| Query ID | NR_024570.1 |
| Query length | 1450 bp |
| Database | rRNA_typestrains/16S ribosomal_RNA |
| Search strategy | Megablast / highly similar sequences |
| RID | KCYCWF2K014 |
| Other algorithm settings | Defaults (not individually changed) |

## 7. Results and Interpretation
The first displayed hit is *Escherichia coli* strain U 5/41, with 100% query coverage, 100.00% identity and E-value 0.0. This is the exact self-match to the query reference.

The next four visible hits show 99–100% query coverage and 99.10–99.24% identity, with E-values displayed as 0.0. These values indicate highly similar 16S rRNA sequences. The top five visible hits are listed in `annotation_table.csv`; a concise transcription is provided in `blast_results.txt`.

The 16S rRNA marker is useful for comparing bacteria, but high similarity alone should not be treated as definitive proof of species identity. Closely related organisms may have highly similar 16S rRNA sequences.

## 8. Conclusion
The NCBI BLASTN search compared the 1450 bp query sequence with sequences in the 16S ribosomal RNA type-strain database. The top results showed very high sequence identity and query coverage. This project demonstrates how BLAST can identify similar sequences and how query coverage, percentage identity and E-value help interpret sequence matches.

## Note
Some accession numbers are truncated in the supplied screenshot. They are marked with an ellipsis rather than guessed. Download the full BLAST report or open each hit to verify the complete accession numbers before final submission.
