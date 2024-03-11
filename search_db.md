## Description:
Performs global alignment between FASTA-formatted query sequences and the specified database of interest. Uses the Needleman-Wunsch algorithm by wrapping the --usearch_global command implemented in VSEARCH.

## Usage:
```
search_db(query.path = NULL,
          uc.out = "VSEARCH_output.uc",
          b6.out = "VSEARCH_output.b6o",
          path = getwd(),
          quick_search = FALSE,
          db_path = NULL,
          db = NULL,
          keep_temp_files=FALSE,
          iddef=2)
```

## Arguments:
<div align="left">

Parameter | Description
:------------------------------------------|:----------------------------
query.path | Path of FASTA-formatted query sequence file. <tr></tr>
uc.out | Path of UC-formatted results output table. <tr></tr>
b6.out | Path of blast6-formatted results output table. <tr></tr>
path | Working path directory (Default is set to current working directory via 'getwd()' <tr></tr>
quick_search | (Default=FALSE) Whether or not to perform a comprehensive database search (i.e. optimal global alignment). If TRUE, performs quick search equivalent to setting VSEARCH parameters "--maxaccepts 100 --maxrejects 100". If FALSE, performs comprehensive search equivalent to setting VSEARCH parameters "--maxaccepts 0 --maxrejects 0" Note: This option is provided for convenience and rough approximation of taxonomy only, set to FALSE for accurate % pairwise identity results. <tr></tr>
db.path | Path of FASTA-formatted database sequence file. Ignored if 'db' parameter is set to anything other than "custom" <tr></tr>
db | Optional: Select any of the standard database option(s) including "16S" (for searching against the NCBI Refseq targeted loci 16S rRNA database), "ITS" (for searching against the NCBI Refseq targeted loci ITS  database. For combined databases in cases where input sequences are dervied from bacteria and fungi, select "16S\\|ITS". Setting to anything other than db=NULL or db="custom" causes 'db.path' parameter to be ignored. <tr></tr>
keep_temp_files | Toggle (TRUE/FALSE). If TRUE, temporary .uc and .b6o output files are kept from VSEARCH --uc and --blast6out commands, respectively. If FALSE, temporary files are removed. <tr></tr>
iddef | Set pairwise identity definition as per VSEARCH definitions (Default=2, and is recommended for highest taxonomic accuracy) (0) CD-HIT definition: (matching columns) / (shortest sequence length). (1) Edit distance: (matching columns) / (alignment length). (2) Edit distance excluding terminal gaps (default definition). (3) Marine Biological Lab definition counting each gap opening (internal or terminal) as a single mismatch, whether or not the gap was extended: 1.0- ((mismatches + gap openings)/(longest sequence length)). (4) BLAST definition, equivalent to --iddef 1 for global pairwise alignments. <tr></tr>

</div>