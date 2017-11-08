Complex reports have different outputs depending on the report type.

# `snp_positions`
For each data subset, a TSV data table and PDF file is produced.
## Tabular Data (TSV file)
The TSV data table contains four histograms, with frequencies over the position of each nucleotide in the reference (0-based coordinates). The four histograms are:
* SNP frequency from reads
* Templated SNP frequency
* Nontemplated SNP frequency
* Frequency of SNPs in silent cassettes

Additionally, several statistics are reported giving information on the similarity of non-templated and templated distributions:
* The [Kolmogorov-Smirnov Test](https://en.wikipedia.org/wiki/Kolmogorov%E2%80%93Smirnov_test)
* The [Cosine Similarity](https://en.wikipedia.org/wiki/Cosine_similarity)

## Graphical Data (PDF file)
### Page 1: Plot of SNP frequency by position in reads and in silent cassettes.
Two plots are given comparing the distribution of the number of inserted, deleted, and substituted bases per base of the amplicon sequence.
### Page 2: Plot of Templated SNP frequency by position, compared to the silent cassettes.
Two plots are given comparing the distribution of inserted, deleted, and substituted bases per base of the amplicon sequence, for templated SNPs in the read data (top, grean), as compared to in the silent cassettes (bottom, red). Annotated VRs are shown at the bottom of the plot along the X-axis in grey.

# `two_subset_comparison`
This report allows the comparison of the positional SNP frequencies of two subsets of data by representing them on the same graph. The [`groupby` and `where` statements](https://github.com/verheytb/vast/wiki/Exporting-reports#selecting-and-grouping-data) are essential to narrow down the analysis to exactly two subsets. If the order of the sample is the opposite of what is required, the `--custom reverse_order=True` argument can be specified.

## Example
With the *Borrelia burgdorferi* B31 sample, we could compare the positional SNP frequencies between SCID and wild-type mice, as follows. 

```
vast report two_subset_comparison --where mstrain==SCID,WT --groupby mstrain
```
The `where` statement ensures that all samples with only those two "mstrain" values, and the `groupby` statement separates the two for comparison.

## Graphical Data (PDF)
### Page 1: Frequency of Templated SNPs in two samples
The frequencies reported are the number of inserted, deleted, and substituted bases per base over the length of the vlsE amplicon.

# `variant_frequency`


## Variant Frequency tabular data
This report outputs a file ending in `.frequency.tsv`, which outputs a row for each variant (that is, each different full-length sequence), and what the frequency of that variant is in each of the data subsets (columns), as a fraction of the reads in that column.

## Re-emergent variants and hotspots of recombination
A file with a 


# `max_variants`

# `aa_positions`

# `aa_op_frequency`