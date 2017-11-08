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
The `parentals` report identifies the number of reads in each subset that are the parental (or reference) sequence. The two columns that are reported are:
* Parental Reads: The number of reads in the subset that are parental.
* Parental Reads (Templated Only): The number of reads in the subset that are parental, including those that differ from the reference by non-templated reads *only*. This is a way to filter out sequencing errors.

# `distinct_variants`
The `distinct_variants` report identifies the size of the set of variants (full-length sequences) in each subset. This number includes as a variant the reference sequence; so every sample will have at least 1 distinct variant. The two columns that are reported are:
* Distinct Variants: The number of distinct variants.
* Distinct Variants (Templated Only): The number of distinct variants, not including those that differ from other variants by non-templated reads *only*.

# `unique_variants`
The `unique_variants` report identifies the uniqueness of the variants in each subset. For each subset in the analysis it identifies the number of variants that are unique to that subset and shared with other subsets. The columns reported in this analysis are:

* Variants in subset: The number of distinct variants (including the reference or parental sequence) in the subset
* Variants in other subsets: the number of distinct variants in all of the other subsets
* Unique variants: The number of distinct variants that are unique to the subset
* Shared variants: the number of distinct variants in the subset that are not unique

# `snp_frequency`
The `snp_frequency` report counts the number of changed bases divided by the number of bases sequenced. This is the total number of inserted, deleted, and substituted bases divided by the length of sequence to which they have been mapped. In this analysis the changed bases are counted per-base, and the SD and N values reflect this. For each subset, the following columns pairs of columns (one for the mean, one for the SD) are added to the report:
* Number of Bases: The number of reads in the subset times the length of the reference. This can be used for calculating the standard error from the mean and standard deviation values in the other columns.
* All SNPs (Mean and SD): Density of inserted, deleted, and substituted bases including both templated and non-templated ones.
* Insertions (Mean and SD): Density of inserted bases including both templated and non-templated insertions.
* Deletions (Mean and SD): Density of deleted bases including both templated and non-templated deletions.
* Substitutions (Mean and SD): Density of substituted bases including both templated and non-templated substitutions.
* All Templated (Mean and SD): Density of inserted, deleted, and substituted bases that are templated.
* Templated Insertions (Mean and SD): Density of inserted bases that are templated.
* Templated Deletions (Mean and SD): Density of deleted bases that are templated.
* Templated Substitutions (Mean and SD): Density of substituted bases that are templated.
* All Non-Templated (Mean and SD): Density of inserted, deleted, and substituted bases that are non-templated.
* Non-Templated Insertions (Mean and SD): Density of inserted bases that are non-templated.
* Non-Templated Deletions (Mean and SD): Density of deleted bases that are non-templated.
* Non-Templated Substitutions (Mean and SD): Density of substituted bases that are non-templated.

# `snp_frequency_vr_ir`
The `snp_frequency_vr_ir` report gives the number of changed bases per base in two regions of each read: the region outside of which no cassettes differ from the reference (invariable region, IR), and the region inside which the cassettes differ from the reference (variable region, VR). The columns analyzed in this analysis are:
* IR Size: the combined length of the two invariable regions (one on each end).
* VR Size: the length of the variable region.
* IR SNPs (Mean, SD, N): The number of inserted, deleted, and substituted bases in the IR divided by the number of bases sequenced in the IR (mean). The SD is per base, and N is the number of bases.
* VR SNPs (Mean, SD, N): The number of inserted, deleted, and substituted bases in the VR divided by the number of bases sequenced in the VR (mean). The SD is per base, and N is the number of bases.

"IR Size", "VR Size", "IR SNPs (Mean)", "IR SNPs (SD)", "IR SNPs (N)",
                                           "VR SNPs (Mean)", "VR SNPs (SD)", "VR SNPs (N)"
# `snp_frequency_annotated_vr`
Similar to the `snp_frequency_vr_ir` report, this analysis allows the measurement of base change densities (also called SNP frequencies) in user-defined variable and invariable regions. These regions are defined using [`vast annotate_vr`](https://github.com/verheytb/vast/wiki/Importing-data#annotating-references-with-variable-regions). The columns reported in this analysis are:
* IR Size: the combined length of all invariable regions.
* VR Size: the combined length of all variable regions.
* IR SNPs (Mean, N): The number of inserted, deleted, and substituted bases per base (mean, and number of bases) in the IRs.
* VR SNPs (Mean, N): The number of inserted, deleted, and substituted bases per base (mean, and number of bases) in the VRs.
* Templated IR SNPs (Mean, N): The number of inserted, deleted, and substituted bases per base (mean, and number of bases) in the IRs, including only templated SNPs.
* Templated VR SNPs (Mean, N): The number of inserted, deleted, and substituted bases per base (mean, and number of bases) in the VRs. including only templated SNPs.
