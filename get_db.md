## Description:
This function downloads taxonomic reference database and formats them for use.

## Usage:
```
get_db(db = "16S_bac", force_update = FALSE, add_taxonomy = FALSE)
```

## Arguments:
<div align="left">

Parameter | Description
:------------------------------------------|:----------------------------
db | Type strain database selection. One of "16S_bac", "16S_arc", "18S_fun", "ITS", or "cpn60". <tr></tr>
force_update | Forces new databases to be downloaded. <tr></tr>
add_taxonomy | Add full taxonomy to header to enable classification of sequences offline. This is primarily for cases of operation with no internet or when computing within an HPC cluster without administrator access. Results in a semicolon (;) delimited FASTA header as follows: Accession_no;d__Domain;p__Phylum;c__Class;o__Order;f__Family;g__Genus;s__Species

</div>