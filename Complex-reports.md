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

## Estimate of the number of possible DNA variants (TSV file)
Based on all the DNA insertions and substitutions, this analysis multiplies the possible sequence variants at each position to estimate the number of full-length DNA variants that can be produced. Since deletions are too complicated to compute (they are mutually exclusive with SNPs at other positions), this number is greatly underestimated.

The second part of this file contains an estimate of the number of variants that can be generated given 1, 2, 3, etc. switches of a given size. This computation gets very slow for greater than two switches, which is the default. To compute a larger number of switches, use `--custom limit_max_num_switches=X` to set to an arbitrary integer X.

## Estimate of the number of possible protein variants (TSV file)
Based on all DNA insertions and substitutions in the silent cassettes, this analysis takes all the possible amino acids or loop inserts that can be generated at each amino acid position and multiplies the number of variants at each position together. As with DNA variants, deletions are not included, and therefore the number is an underestimate.

# `aa_positions`
This report examines the frequency of amino acid variation observed at each position of the amino acid sequence as it is inferred by translating the reference DNA sequences.

## Translation methods:
Since translated reads can encounter problems where frameshift mutations arise at a low frequency, it is important to address frameshifts in translated data. For the purposes of this analysis, several methods were used in combination
* in-frame filtering: only includes reads that are the same frame as the reference they are mapped to
* native/corrected sequence: native sequences do not have any frameshift correction; however, they would still be filtered out by in-frame filtering. Corrected sequences remove any indels if they are not resolved back into frame within a distance of 20 bp.
* templated/non-templated/all SNPs: in some antigenic variation systems, templated SNPs are in-frame, and therefore, using only templated SNPs can eliminate frameshifting errors. However, it is also useful to study non-templated mutations; therefore, both numbers are output. "All SNPs" refers to including both templated and non-templated SNPs in the protein translations, though they are subject to in-frame filtering.

## Tabular amino acid position data (TSV file)
in the `.tsv` file output, there are three tables included. The first is the frequency of variant amino acids at each position in the peptide, using 6 different combinations of translation methods. The second is the frequency of variant amino acids at each position in the peptide, as is found in the silent cassettes, using two methods of translation. The third is similar to the first, except instead of frequencies, the actual numbers of observed variant amino acids is reported.

## Data2bfactor for PyMol output (*.txt)
In order to display amino acid frequencies on a 3D structure of the antigen protein, these `data2b_***.txt` files are output, for both theoretical frequencies (the frequencies of amino acid variation in the cassettes) and observed frequencies. A separate file is also output for different methods of sequence translation. These files can be imported using the data2bfactor.py script available [here](http://pldserver1.biochem.queensu.ca/~rlc/work/pymol/) onto a PDB structure of the protein when it is opened in PyMol.

# `aa_op_frequency`
This analysis is to look at all the amino acid insertions, deletions, and substitutions and their frequency. This analysis outputs a single TSV file with a list of all of the possible SNPs, as well as their frequency in each of the data subsets.

## Example
Using the *Borrelia burgdorferi* B31 dataset, we can use the following command to compare the frequency of different amino-acid changes:
```
vast report aa_op_frequency --where mstrain==SCID,WT --groupby mstrain
```
The first few lines of the output is as follows:

mstrain|||||SCID|WT
---|---|---|---|---|---|---
Number of Reads|||||7299|5401
Position|Reference|Op (ie. SNP)|Shorthand|Frequency in Cassettes		
299|D|(197, 'I', 'KDN')|D299^KDN|0|0.001164543|0.000277726
264|D|(162, 'S', 'N')|D264N|0.108849903|0.012849934|0.03724156
187|V|(85, 'S', 'A')|V187A|0|0.000767228|0.000296241
154|D|(52, 'D', 2)|D154d2|0.033333333|0.000301411|0.000296241
240|D|(138, 'S', 'G')|D240G|0.695555556|0.037470886|0.031105351

