Analysis of the data in VAST databases is conducted by exporting reports. Reports are available on an ever-expanding set of analyses, and can be applied to the dataset using flexible selecting and grouping functions to compare different subsets of the database.

VAST outputs each report in a new directory in `my_database/Reports/` that is named with a timestamp, the name of the report, and any groupby or where statements used. This is called the report directory. Inside each report directory is a file called `info` that contains the date of the analysis and the parameters used, along with all of the output data. Generally speaking, reports are output as tab-separated values (TSV) files for numerical output or Adobe Portable Document Format (PDF) for graphical output, unless otherwise specified.

# Selecting and grouping data
By default, analysis is carried out on all the data lumped together, grouped only by the reference, since reads aligned to different references should not be combined.

Reads can be grouped by any of the tags in the ontology using `--groupby` arguments. The tags that are available for use can be displayed using the `vast dbstats --ontology` command, and any combination of the tags can be used. To restrict the analysis to a subset of the database instead of the whole, use `--where` arguments to define the tags and values that you wish to exclude or include.

## Example
In the *Borrelia burgdorferi* B31 experiment we have been using as an example, we could measure the SNP frequency in our data using `snp_frequency` report. In order to compare the SNP frequencies in both SCID and wild-type mice, we could then stratify the reads by the mouse strain (the tag we used was called "mstrain"), as follows:

```
vast report snp_frequency --groupby mstrain
```
This would lead to the reads being grouped by the reference to which they were aligned, as well as by the mouse strain they were associated with. Data can also be grouped by multiple tags by listing them after `--groupby` separated by spaces:
```
vast report snp_frequency --groupby mstrain bclone week
```
With or without grouping, the data to be included can be defined using `--where` arguments. For example, to carry out the above analysis using only those reads that were amplified with the Phusion polymerase, we could use the following:
```
vast report snp_frequency --groupby mstrain bclone week --where amplification==phusion
```
Or, to exclude reads that were from SCID mice, we could use:
```
vast report snp_frequency --groupby mstrain bclone week --where mstrain!=SCID
```
Just like `groupby` statements, multiple `where` statements can be used when separated by spaces:
```
vast report snp_frequency --groupby mstrain bclone week --where amplification==phusion mstrain!=SCID
```
The use of multiple where statements leads to analysis of only those reads that satisfy *all* conditions. However, several possible values can be specified for a tag such that any of them result in inclusion or exclusion. For example:
```
vast report snp_frequency --where week==1,2,3 bclone!=GCB2959,GCB2960
```
In this example, read data from weeks 1-3 would be included, and samples from mice infected with GCB2959 and GCB2960 strains would be excluded.

# Report types
Currently, VAST supplies a number of automated analyses implemented as different types of reports. Simple reports are differentiated from complex reports in that the results of the entire analysis are contained in a single TSV file; complex reports output a separate file (or multiple files) for each data subset.

See [Simple reports](https://github.com/verheytb/vast/wiki/Simple-reports) and [Complex reports](https://github.com/verheytb/vast/wiki/Complex-reports) for more information.

# Usage
```
usage: vast.py report [-h] [--groupby tag [tag ...]]
                      [--where tag==val1,val2 | tag!=val1,val2 [tag==val1,val2 | tag!=val1,val2 ...]]
                      [--custom arg=value [arg=value ...]]
                      {parentals,snp_positions_cassettes,snp_frequency,aa_op_frequency,snp_frequency_annotated_vr,snp_frequency_vr_ir,variant_frequency,max_variants,snp_positions,unique_variants,aa_positions,two_subset_comparison,distinct_variants}

positional arguments:
  {parentals,snp_positions_cassettes,snp_frequency,aa_op_frequency,snp_frequency_annotated_vr,snp_frequency_vr_ir,variant_frequency,max_variants,snp_positions,unique_variants,aa_positions,two_subset_comparison,distinct_variants}
                        Specify the quantity to be measured.

optional arguments:
  -h, --help            show this help message and exit
  --groupby tag [tag ...]
                        Group samples by the supplied tag(s). Specify "-g +"
                        to group by all possible tags (ie. to separate all
                        samples from each other).
  --where tag==val1,val2 | tag!=val1,val2 [tag==val1,val2 | tag!=val1,val2 ...]
                        Select a subset of the data by including or samples
                        with certain tags.
  --custom arg=value [arg=value ...]
                        Specify advanced options for specific reports, where
                        supported. See documentation for details.
```
