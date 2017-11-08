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

## Graphical Data (PDF file)
### Page 1: Frequency of Templated SNPs in two samples
The frequencies reported are the number of inserted, deleted, and substituted bases per base over the length of the vlsE amplicon.

# `variant_frequency`
This analysis looks at the frequency of each variant and whether they are shared among different samples/subsets or not.  Each variant represents a unique combination of templated SNPs. For the purposes of this analysis, variants are differentiated only by *templated* SNPs, so that sequence errors do not needlessly complicate the analysis.

## Variant Frequency tabular data (TSV file)
This report outputs a file ending in `.frequency.tsv`, which outputs a row for each variant (that is, each different full-length sequence), and what the frequency of that variant is in each of the data subsets (columns), as a fraction of the reads in that column.

## Re-emergent variants and hotspots of recombination (PDF file)
In files ending in `.reemergence_hotspots.pdf`, VAST shows the positional SNP frequencies from variants that are present in more than one subset. Templated SNP frequencies are shown (top, blue) for these "re-emergent" or shared variants, and compared to SNP frequencies in the silent cassettes (bottom, red).

## Common Variants tabular data (TSV file)
In the `.commonvariants.tsv` files, each subset is found in both the x- and y-axes, and the number of variants that are shared between the two subsets are shown at the intersection. The number reported is the number of shared variants divided by the combined number of variants (the [intersection divided by the union).

## Unique Variants tabular data (TSV file)
In the `.uniquevariants.tsv` files, each subset is found in both the x- and y-axes, and in each cell the number of variants that are shared between the two subsets on each axis are shown. The number reported is the number of variants *not shared* between the two, divided by the combined number of variants (the symmetric difference divided by the union).

## Shared and Common Variants Graphical data (PDF file)
The data from the Unique and Common variants tables is shown graphically in a file ending in `.common_unique_variants.pdf`. 
### Page 1: Common Variants
This analysis shows a heatmap of the fraction of variants that are shared (the intersection divided by the union) between all combinations of the data subsets.
### Page 2: Unique Variants
This analysis shows a heatmap of the fraction of variants that are not shared (the symmetric difference divided by the union) between all combinations of the data subsets.

## Venn diagrams and higher level set comparison (TSV files)
VAST can output set comparisons in the form of Venn diagrams with arbitrary dimensionality. By default, VAST only computes up to 4-way Venns, but this can be increased using the `--custom max_venn=X` (where X is the maximum number of sets to compare). VAST will compute all the 1-Venns, 2-Venns, 3-Venns, etc. that are possible given the number of subsets that are defined using the `groupby` and `where` arguments, so caution must be taken not to compute too many within a reasonable amount of time.

VAST outputs files ending in `.vennX-shared.tsv` where X is the number of sets being compared. Each file has one row per Venn diagram.

### Example
We used the following command from the *Borrelia burgdorferi* B31 dataset to examine the overlap of variants from week 2 through 5 in a single mouse.
```
vast report variant_frequency --groupby week --where week==2,3,5 mstrain==WT mouse==1 bclone==GCB2959
```
Three `.vennX-shared.tsv` files are generated. The `B31.venn3-shared.tsv` has the 3-Venn diagram data as follows:

Set A|Set B|Set C|A|B|C|A, B|A, C|B, C|A, B, C
---|---|---|---|---|---|---|---|---|---
week=2|week=3|week=5|25|51|205|0|1|0|0

The first three columns show what sets A, B, and C are; they correspond to weeks 2, 3, and 5. Column A is the number of variants unique to A; Columns with multiple letters are the number of variants that are shared between those sets but not with any others. Therefore, each row provides all of the numbers to draw a Venn diagram for the sets being compared.

# `max_variants`
The `max_variants` reports an estimated number of possible variants at both the nucleotide and protein level, based on the reference sequences and their associated cassettes. 

# `aa_positions`

# `aa_op_frequency`