# Adding a reference
A **reference** is composed of the starting antigen sequence, as well as the sequence of its associated donor alleles (or silent cassettes). A reference must be added before any sequence data is added, and all the references referred to by the sequence data must exist in the database to be added.

The reference is the sequence to which any silent cassette sequences and read data will be mapped. Providing silent cassette sequences is optional, but recommended where they are available. Silent cassette data is essential for distinguishing between templated and non-templated sequence changes. The names of the silent cassettes are taken from the FASTA labels.

When adding a reference, it is also required to provide an offset with the reference sequence. This is the number of bases from the start codon to the beginning of the amplicon. For example, for amplicons that begin precisely at the start codonwith `ATG...`, the offset would be 0. The offset is used for anything requiring translated nucleotide sequence to identify the correct frame, as well as for numbering of the nucleotide positions relative to the start of the gene.

## Example
To add the *vls* system of *Borrelia burgdorferi* strain B31 to the database, we will use two FASTA files:
* [B31_amplicon.fasta](https://github.com/verheytb/vast/blob/master/sample_files/B31_amplicon_trimmed.fasta) contains the "unswitched" *vlsE* amplicon sequence, and has an offset of 307 (the amplicon starts with the 308th nucleotide, so the offset is the number of nucleotides prior to that one).
* [B31_cassettes_with_17bpDR.fasta](https://github.com/verheytb/vast/blob/master/sample_files/B31_cassettes_with_17bpDR.fasta) contains one entry for each cassette, numbered according to the convention with "Cassette_2" being proximal to *vlsE* and "Cassette_16" being distal to *vlsE*.

To import this reference and the accompanying cassettes, we would navigate to the folder where they are contained and use the following command:
```bash
vast add_reference B31 B31_amplicon.fasta 307 -c B31_cassettes_with_17bpDR.fasta
```
We have specified that the "name" for the purposes of this database is "B31".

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

# Annotating references with variable regions
Some analyses optionally refer to [annotated variable regions](https://github.com/verheytb/vast/wiki/Terminology-and-conventions#annotated-variable-regions). This is useful for comparing frequencies of SNPs inside and outside of canonical regions of an antigen.

## Example
For *Borrelia burgdorferi* B31, we set the following variable regions as canonical:
450–495, 534–591, 612–633, 708–759, 783–819, 894–909. These were entered into VAST as follows:
```
vast annotate_vr B31 450 495 534 591 612 633 708 759 783 819 894 909
```
If the reference has an offset of 301 bp, these could also be entered relative to the reference sequence start, using `-r`:
```
vast annotate_vr -r B31 149 194 233 290 311 332 407 458 482 518 593 608
```

## Usage
```
usage: vast annotate_vr [-h] [-r] [-f] refid x [x ...]

positional arguments:
  refid           The name of a reference already in the database.
  x               a list of start and stop coordinates (eg., for two regions:
                  17 29 35 63). Each pair is [start, stop) in 0-based
                  coordinates and is relative to the start of the gene (not
                  the reference sequence).

optional arguments:
  -h, --help      show this help message and exit
  -r, --relative  When specified, coordinates are relative to reference, not
                  vlsE gene.
  -f, --force     Overwrite variable region annotations already in the
                  database.
```

# Adding sequence data

## Creating a sample ontology
Rather than directly specifying the FASTA/FASTQ files to be imported at the command line, VAST imports a **sample ontology** that identifies the location of the FASTA/FASTQ files and associates **tags** with each sample. Sample ontologies are in comma-separated values (CSV) format and can be exported from most spreadsheet programs. The first row is dedicated to column headers, and each row represents a sample. The first column is the path to each FASTA/FASTQ files containing the sequence data. Note that although FASTQ files are currently supported, VAST does not have any supported functions that rely on sequence quality data. The second column is the name of the reference in the VAST database to which the reads are to be mapped. The name is case-sensitive and VAST will produce an error for samples associated with a reference that has not been added to the database.

Columns 3 and beyond are used to define the metadata for each sample being imported. A virtually unlimited number of tags can be used to identify samples, and this is generally useful to distinguish samples based on their strain ID, infection model ID, isolation site, time point, culture conditions, and anything else that distinguishes samples. The names of these tags are to be located in the first row, and the values of these tags for each sample is identified in each sample row. Note that if two samples have identical tags, they will be indistinguishable upon addition to the database.

Filename|Reference|Tag1|Tag2|Tag3|Tag4|...
---|---|---|---|---|---|---
/path/to/file1.fasta|Reference_name|Value1|Value2|Value3|Value4|...
/path/to/file2.fasta|Reference_name|Value1|Value2|Value3|Value4|...
...|...|...|...|...|...|...

## Example
For details of this experimental samples used in this example, see our [publication](https://doi.org/10.1111/mmi.13873). The sample ontology file we used ([sample_ontology.csv](https://github.com/verheytb/vast/blob/master/sample_files/sample_ontology.csv)) identifies samples from *Borrelia burgdorferi* from a mouse model of infection with a time course, different strains of *Borrelia burgdorferi*, different mouse strains, and different tissue samples, as well as a variety of controls. Although ideally the tags are designed to distinguish all samples, two samples in this ontology are indistinguishable: `/path/to/reads/B31_W0_Clone2.fasta`	and `/path/to/reads/B31_Phusion.fasta`, but this is not a problem since they represent virtually identical samples.

To import the reads, use the following command:
```bash
vast add_reads sample_ontology.csv
```

## Importing additional ontologies
When a database already contains imported reads, using `vast add_reads` can be used to add additional reads to the database. If any of the reads exist in the database already, there are several options for how to handle them:
- `--replace`: this option replaces the sample tags in the database with those of the provided ontology. This is useful for changing the sequence ontology of reads already in the database. This is the recommended way to reconfigure and expand an existing database of reads.
- `--merge`: this option adds tags from the new ontology, but does not override the values of tags already in the database.
- `--force`: this option overrides existing tags with their new values from the new ontology, but does not add new tags to the existing database.
- `--merge --force`: These two options in combination update existing tags and add ones from the new ontology, but leave unchanged those tags that are absent from the new ontology.


## Usage
```
usage: vast add_reads [-h] [-r] [-f] [-m] csv_file

positional arguments:
  csv_file       A csv file with a header row and the following columns: 1.
                 Sample FASTA/Q filename 2. Reference name 3+. Sample Tags
                 (eg. Strain, Time Point, Conditions). Note that the reference
                 name and the cassettes name must refer to sequences already
                 entered in the database.

optional arguments:
  -h, --help     show this help message and exit
  -r, --replace  For reads already in the database, tags will be entirely
                 replaced to reflect those being imported. Overrides --force
                 and --merge.
  -f, --force    Overwrites tags for reads already in the database. Combine
                 with --merge to retain tags not present in the reads being
                 imported.
  -m, --merge    If the reads being imported already exist in the database,
                 any new tags will be added, but not overwritten unless
                 --force is also specified.
```