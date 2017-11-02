VAST employs a novel alignment strategy (see [Verhey et. al., 2017](https://doi.org/10.1111/mmi.13873)) to ensure that antigenic variants produced through segmental recombination can be traced in a consistent and unbiased way.

![Alignment Method](https://github.com/verheytb/vast/blob/master/images/alignments.png)

This strategy requires that a multiple alignment of the cassettes be computed using `vast align_cassettes`, shown in **B**-**F**. Then, reads are aligned to the reference and cassettes using `vast map`, shown in **G**-**I**.

# Aligning silent cassettes
## Example

## Usage
```bash
usage: vast align_cassettes [-h] [-p aln_file] [-f]

optional arguments:
  -h, --help            show this help message and exit
  -p aln_file, --preset aln_file
                        A .p file representing previously computed multiple
                        alignment.
  -f, --force           Force recomputing alignments already in the database.
```
# Mapping sequences
## Example

## Usage
```bash
usage: vast map [-h] [-j] [-f] [-c CPUS]

optional arguments:
  -h, --help            show this help message and exit
  -j, --justify         Do not use all equivalent alignments; instead, use a
                        single alignment that is the left-justified one. This
                        eliminates read mapping ambiguity and decreases memory
                        usage, but introduces a bias into alignments.
  -f, --force           Remap already mapped reads.
  -c CPUS, --cpus CPUS  Specify the number of CPUs to use for processing.
```

# Mapping protein sequences
## Usage
```bash
usage: vast map_proteins [-h]

optional arguments:
  -h, --help  show this help message and exit
```