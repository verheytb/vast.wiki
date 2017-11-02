VAST employs a novel alignment strategy (see [Verhey et. al., 2017](https://doi.org/10.1111/mmi.13873)) to ensure that antigenic variants produced through segmental recombination can be traced in a consistent and unbiased way.

![Alignment Method](https://github.com/verheytb/vast/blob/master/images/alignments.png)

This strategy requires that a multiple alignment of the cassettes be computed using `vast align_cassettes`, shown in **B**-**F**. Then, reads are aligned to the reference and cassettes using `vast map`, shown in **G**-**I**.

# Aligning silent cassettes
The algorithm makes a multiple sequence alignment for each reference in the database that has cassette sequences associated with it. Although the command is simple, the multiple alignment is computed in two steps:
1. Doing a local alignment of each cassette to the reference retaining all equivalent alignments.
2. Finding the optimal multiple alignment using a simulated annealing algorithm.

## Example
To align the cassettes for all references in the database without already computed multiple sequence alignments:
```bash
vast align_cassettes
```
The `--force` option can also be used to recompute multiple sequence alignments for references that already had them. Upon running the commmand, the `/my_database/Cassette Alignments/` folder will be populated with all equivalent multiple sequence alignments. Any of these can be imported manually as the basis alignment, using the `--prealigned` option. Otherwise, ********************************************

## Usage
```
usage: vast align_cassettes [-h] [-p pyc_file] [-f]

optional arguments:
  -h, --help            show this help message and exit
  -p pyc_file, --prealigned pyc_file
                        A .pyc file representing previously computed multiple
                        alignment.
  -f, --force           Force recomputing alignments already in the database.
```

# Mapping sequences
Once the cassette sequences have been aligned for each reference, sequence data can be mapped to the reference. 

## Example
Unmapped reads are mapped using the following command:
```bash
vast map
```
In addition, the `--force` option can be used to map previously mapped reads in the database.

## Usage
```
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

# Mapping translated sequences

## Example


## Usage
```
usage: vast map_proteins [-h]

optional arguments:
  -h, --help  show this help message and exit
```