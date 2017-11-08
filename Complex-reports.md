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

# `snp_positions_cassettes`


# `a_vs_b`

# `variant_frequency`

# `max_variants`

# `aa_positions`

# `aa_op_frequency`