## Description:
This function effectively wraps isoQC, isoTAX, and isoLIB steps into a single command for convenience. Input can be a single directory or a list of directories to process at once. If multiple directories are provided, the resultant libraries can be sequentially merged together by toggling the parameter 'merge=TRUE'. All other respective parameters from the wrapped functions can be passed through this command. . The The respective input parameters from the wrappred can be passed through this command with exception of the .creates a strain library by grouping closely related strains of interest based on sequence similarity. For adding new sequences to an already-established strain library, specify the .CSV file path of the older strain library using the 'old_lib_csv" parameter.

This function creates a strain library by grouping closely related strains of interest based on sequence similarity. For adding new sequences to an already-established strain library, specify the .CSV file path of the older strain library using the 'old_lib_csv" parameter.

## Usage:
```
isoLIB(input = NULL,
       old_lib_csv = NULL,
       export_html = TRUE,
       export_csv = TRUE,
       include_warnings = FALSE,
       strain_group_cutoff = 0.995,
       phylum_cutoff = 75,
       class_cutoff = 78.5,
       order_cutoff = 82,
       family_cutoff = 86.5,
       genus_cutoff = 96.5,
       species_cutoff = 98.7)
```

## Arguments:
<div align="left">

Parameter | Description
:------------------------------------------|:----------------------------
input | Path of CSV output file from isoTAX step.<tr></tr>
old_lib_csv | Optional: Path of CSV output isoLIB file or combined isoLIB file from previous run(s)<tr></tr>
export_html | (Default=TRUE) Output the results as an HTML file<tr></tr>
export_csv | (Default=TRUE) Output the results as a CSV file.<tr></tr>
include_warnings | (Default=FALSE) Whether or not to keep sequences with poor alignment warnings from Step 2 'isoTAX' function. Set TRUE to keep warning sequences, and FALSE to remove warning sequences.<tr></tr>
strain_group_cutoff | (Default=0.995) Similarity cutoff (0-1) for delineating between strain groups. 1 = 100% identical/0.995=0.5% difference/0.95=5.0% difference/etc.<tr></tr>
phylum_cutoff | Percent cutoff for phylum rank demarcation<tr></tr>
class_cutoff | Percent cutoff for class rank demarcation<tr></tr>
order_cutoff | Percent cutoff for order rank demarcation<tr></tr>
family_cutoff | Percent cutoff for family rank demarcation<tr></tr>
genus_cutoff | Percent cutoff for genus rank demarcation<tr></tr>
species_cutoff | Percent cutoff for species rank demarcation<tr></tr>

</div>