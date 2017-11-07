Simple reports differ from complex reports in that they only output a single file, in TSV format. The general arrangement of the TSV file is as follows:

Reference|Number of reads in subset|Tag 1|Tag 2|Tag ...|Metric 1|Metric 2|Metric ...
---|---|---|---|---|---|---|---
*value*|*value*|*value*|*value*|...|*value*|*value*|...
*value*|*value*|*value*|*value*|...|*value*|*value*|...
...|...|...|...|...|...|...|...

Each row is a data subset; data is subset according to [`groupby` and `where` statements](https://github.com/verheytb/vast/wiki/Exporting-reports#selecting-and-grouping-data). Any empty subsets are excluded from the spreadsheet. The data subset being referred to by each row is derived from the tags and values, and the metrics being analyzed are shown for each row.

# Example
For an example from our *Borrelia burgdorferi* B31 study, we can break the dataset into groups based on the mouse strain used for infection, and then get the total number of distinct variants for each subset, as follows:
```
vast report distinct_variants --groupby mstrain
```
The resulting table is found in `my_database/Reports/yyyy-mm-dd_hh-mm-ss_distinct_variants_groupby_mstrain/report.tsv`:

Reference|Number of Reads in Subset|mstrain|Distinct Variants|Distinct Variants (Templated Only)
---|---|---|---|---
B31|915||41|4
B31|7299|SCID|3629|3332
B31|5401|WT|3067|2863

# `parentals`
The `parentals` report identifies the fraction of each subset that is the parental (or reference) variant. The two columns that are reported are:
* Parental Reads: The number of reads in the subset that are parental.
* Parental Reads (Templated Only): The number of reads in the subset that are parental, including those that differ from the reference by non-templated reads *only*. This is a way to filter out sequencing errors.

# `distinct_variants`

# `unique_variants`

# `snp_frequency`

# `snp_frequency_vr_ir`

# `snp_frequency_annotated_vr`