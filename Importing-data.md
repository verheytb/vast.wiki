# Adding a reference
A **reference** is composed of the starting antigen sequence, as well as the sequence of its associated donor alleles (or silent cassettes). A reference must be added before any sequence data is added, and all the references referred to by the sequence data must exist in the database to be added.

The reference is the sequence to which any silent cassette sequences and read data will be mapped. Providing silent cassette sequences is optional, but recommended where they are available. Silent cassette data is essential for distinguishing between templated and non-templated sequence changes.

When adding a reference, it is also important to provide an offset to the reference sequence. This is the number of bases from the start codon to the beginning of the amplicon. For example, for amplicons that begin precisely at the start codonwith `ATG...` precisely at the start codon, the offset would be 

## Example
To add the *vls* system of *Borrelia burgdorferi* strain B31 to the database, we will use two FASTA files:
* [B31_amplicon.fasta](https://github.com/verheytb/vast/blob/master/sample_files/B31_amplicon.fasta) contains the "unswitched" *vlsE* sequence.
* [B31_cassettes_with_17bpDR.fasta](https://github.com/verheytb/vast/blob/master/sample_files/B31_cassettes_with_17bpDR.fasta)

## Usage
```
usage: vast add_reference [-h] [-c cassettes_fasta]
                          name reference_fasta offset

positional arguments:
  name                  A name for the reference file (avoid all whitespace
                        characters).
  reference_fasta       A FASTA file with a single reference sequence.
  offset                The 0-based starting position of the reference
                        sequence relative to the start of the gene.

optional arguments:
  -h, --help            show this help message and exit
  -c cassettes_fasta, --cassettes cassettes_fasta
                        A FASTA file with the cassette sequences.
```

# Adding sequence data

## Sequence Requirements
...
## Sample Ontology
...
[sample_ontology.csv](https://github.com/verheytb/vast/blob/master/sample_files/sample_ontology.csv)