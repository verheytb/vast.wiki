# Adding a reference
A **reference** is composed of the starting antigen sequence, as well as the sequence of its associated donor alleles (or silent cassettes). A reference must be added before any sequence data is added, and all the references referred to by the sequence data must exist in the database to be added.

The reference is the sequence to which any silent cassette sequences and read data will be mapped. Providing silent cassette sequences is optional, but recommended where they are available. Silent cassette data is essential for distinguishing between templated and non-templated sequence changes. The names of the silent cassettes are taken from the FASTA labels.

When adding a reference, it is also important to provide an offset to the reference sequence. This is the number of bases from the start codon to the beginning of the amplicon. For example, for amplicons that begin precisely at the start codonwith `ATG...`, the offset would be 0. The offset is used for anything requiring translated nucleotide sequence to identify the correct frame, as well as for numbering of the nucleotide positions relative to the start of the gene.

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

# Adding sequence data

## Creating a sample ontology
Rather than directly specifying the FASTA/FASTQ files to be imported at the command line, VAST imports a **sample ontology** that identifies the location of the FASTA/FASTQ files and associates **tags** with each sample. Sample ontologies are in comma-separated values (CSV) format and can be exported from most spreadsheet programs. The first row is reserved for the column headers, and each row represents a sample. The first column 

Filename|Reference|Tag1|Tag2|Tag3|Tag4|...
---|---|---|---|---|---|---
/path/to/file1.fasta|Reference_name|Value1|Value2|Value3|Value4|...
/path/to/file2.fasta|Reference_name|Value1|Value2|Value3|Value4|...
...|...|...|...|...|...|...

## Example
For details of this experimental samples used in this example, see our [publication](https://doi.org/10.1111/mmi.13873). The sample ontology file we used ([sample_ontology.csv](https://github.com/verheytb/vast/blob/master/sample_files/sample_ontology.csv))

| Filename                                    | Reference | mstrain | bstrain | bclone  | mouse | week | organ   | unswitched | amplification | pyridostatin | 
|---------------------------------------------|-----------|---------|---------|---------|-------|------|---------|------------|---------------|--------------| 
| /path/to/reads/B31SCID_W1Blood_C2M1.fasta   | B31       | SCID    | B31     | GCB2958 | 1     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W1Blood_C2M2.fasta   | B31       | SCID    | B31     | GCB2958 | 2     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W1Blood_C2M3.fasta   | B31       | SCID    | B31     | GCB2958 | 3     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W1Blood_C3M1.fasta   | B31       | SCID    | B31     | GCB2959 | 1     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W1Blood_C3M2.fasta   | B31       | SCID    | B31     | GCB2959 | 2     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W1Blood_C3M3.fasta   | B31       | SCID    | B31     | GCB2959 | 3     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W1Blood_C4M1.fasta   | B31       | SCID    | B31     | GCB2960 | 1     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W1Blood_C4M2.fasta   | B31       | SCID    | B31     | GCB2960 | 2     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W1Blood_C4M3.fasta   | B31       | SCID    | B31     | GCB2960 | 3     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W2Ear_C2M1.fasta     | B31       | SCID    | B31     | GCB2958 | 1     | 2    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W2Ear_C2M2.fasta     | B31       | SCID    | B31     | GCB2958 | 2     | 2    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W2Ear_C2M3.fasta     | B31       | SCID    | B31     | GCB2958 | 3     | 2    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W2Ear_C3M1.fasta     | B31       | SCID    | B31     | GCB2959 | 1     | 2    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W2Ear_C3M2.fasta     | B31       | SCID    | B31     | GCB2959 | 2     | 2    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W2Ear_C3M3.fasta     | B31       | SCID    | B31     | GCB2959 | 3     | 2    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W2Ear_C4M1.fasta     | B31       | SCID    | B31     | GCB2960 | 1     | 2    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W2Ear_C4M3.fasta     | B31       | SCID    | B31     | GCB2960 | 3     | 2    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W3Ear_C2M1.fasta     | B31       | SCID    | B31     | GCB2958 | 1     | 3    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W3Ear_C2M2.fasta     | B31       | SCID    | B31     | GCB2958 | 2     | 3    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W3Ear_C2M3.fasta     | B31       | SCID    | B31     | GCB2958 | 3     | 3    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W3Ear_C3M1.fasta     | B31       | SCID    | B31     | GCB2959 | 1     | 3    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W3Ear_C3M2.fasta     | B31       | SCID    | B31     | GCB2959 | 2     | 3    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W3Ear_C3M3.fasta     | B31       | SCID    | B31     | GCB2959 | 3     | 3    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W3Ear_C4M2.fasta     | B31       | SCID    | B31     | GCB2960 | 2     | 3    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W3Ear_C4M3.fasta     | B31       | SCID    | B31     | GCB2960 | 3     | 3    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W4Ear_C2M1.fasta     | B31       | SCID    | B31     | GCB2958 | 1     | 4    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W4Ear_C2M2.fasta     | B31       | SCID    | B31     | GCB2958 | 2     | 4    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W4Ear_C2M3.fasta     | B31       | SCID    | B31     | GCB2958 | 3     | 4    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W4Ear_C3M1.fasta     | B31       | SCID    | B31     | GCB2959 | 1     | 4    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W4Ear_C3M2.fasta     | B31       | SCID    | B31     | GCB2959 | 2     | 4    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W4Ear_C3M3.fasta     | B31       | SCID    | B31     | GCB2959 | 3     | 4    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W4Ear_C4M1.fasta     | B31       | SCID    | B31     | GCB2960 | 1     | 4    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W4Ear_C4M2.fasta     | B31       | SCID    | B31     | GCB2960 | 2     | 4    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W4Ear_C4M3.fasta     | B31       | SCID    | B31     | GCB2960 | 3     | 4    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Bladder_C2M1.fasta | B31       | SCID    | B31     | GCB2958 | 1     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Bladder_C2M2.fasta | B31       | SCID    | B31     | GCB2958 | 2     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Bladder_C2M3.fasta | B31       | SCID    | B31     | GCB2958 | 3     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Bladder_C3M1.fasta | B31       | SCID    | B31     | GCB2959 | 1     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Bladder_C3M2.fasta | B31       | SCID    | B31     | GCB2959 | 2     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Bladder_C3M3.fasta | B31       | SCID    | B31     | GCB2959 | 3     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Bladder_C4M1.fasta | B31       | SCID    | B31     | GCB2960 | 1     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Bladder_C4M2.fasta | B31       | SCID    | B31     | GCB2960 | 2     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Bladder_C4M3.fasta | B31       | SCID    | B31     | GCB2960 | 3     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Culture.fasta      | B31       |         | B31     | mixture |       | 5    | culture | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Ear_C2M1.fasta     | B31       | SCID    | B31     | GCB2958 | 1     | 5    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Ear_C2M2.fasta     | B31       | SCID    | B31     | GCB2958 | 2     | 5    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Ear_C2M3.fasta     | B31       | SCID    | B31     | GCB2958 | 3     | 5    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Ear_C3M1.fasta     | B31       | SCID    | B31     | GCB2959 | 1     | 5    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Ear_C3M2.fasta     | B31       | SCID    | B31     | GCB2959 | 2     | 5    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Ear_C3M3.fasta     | B31       | SCID    | B31     | GCB2959 | 3     | 5    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Ear_C4M1.fasta     | B31       | SCID    | B31     | GCB2960 | 1     | 5    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Ear_C4M2.fasta     | B31       | SCID    | B31     | GCB2960 | 2     | 5    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Heart_C2M1.fasta   | B31       | SCID    | B31     | GCB2958 | 1     | 5    | heart   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Heart_C2M2.fasta   | B31       | SCID    | B31     | GCB2958 | 2     | 5    | heart   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Heart_C2M3.fasta   | B31       | SCID    | B31     | GCB2958 | 3     | 5    | heart   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Heart_C3M1.fasta   | B31       | SCID    | B31     | GCB2959 | 1     | 5    | heart   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Heart_C3M2.fasta   | B31       | SCID    | B31     | GCB2959 | 2     | 5    | heart   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Heart_C3M3.fasta   | B31       | SCID    | B31     | GCB2959 | 3     | 5    | heart   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Heart_C4M1.fasta   | B31       | SCID    | B31     | GCB2960 | 1     | 5    | heart   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Heart_C4M2.fasta   | B31       | SCID    | B31     | GCB2960 | 2     | 5    | heart   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Joint_C2M1.fasta   | B31       | SCID    | B31     | GCB2958 | 1     | 5    | joint   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Joint_C2M3.fasta   | B31       | SCID    | B31     | GCB2958 | 3     | 5    | joint   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Joint_C3M1.fasta   | B31       | SCID    | B31     | GCB2959 | 1     | 5    | joint   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Joint_C3M2.fasta   | B31       | SCID    | B31     | GCB2959 | 2     | 5    | joint   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Joint_C3M3.fasta   | B31       | SCID    | B31     | GCB2959 | 3     | 5    | joint   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Joint_C4M1.fasta   | B31       | SCID    | B31     | GCB2960 | 1     | 5    | joint   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Joint_C4M2.fasta   | B31       | SCID    | B31     | GCB2960 | 2     | 5    | joint   | 0          | phusion       |              | 
| /path/to/reads/B31SCID_W5Joint_C4M3.fasta   | B31       | SCID    | B31     | GCB2960 | 3     | 5    | joint   | 0          | phusion       |              | 
| /path/to/reads/B31_10P_0uM.fasta            | B31       |         | B31     | mixture |       | 0    |         | 0          | phusion       | 0            | 
| /path/to/reads/B31_Insert.fasta             | B31       |         | B31     | GCB2958 |       | 0    |         | 1          | insert        |              | 
| /path/to/reads/B31_P10_10uM.fasta           | B31       |         | B31     | mixture |       | 0    |         | 0          | phusion       | 10           | 
| /path/to/reads/B31_P10_30uM.fasta           | B31       |         | B31     | mixture |       | 0    |         | 0          | phusion       | 30           | 
| /path/to/reads/B31_Phusion.fasta            | B31       |         | B31     | GCB2958 |       | 0    |         | 1          | phusion       |              | 
| /path/to/reads/B31_Q5.fasta                 | B31       |         | B31     | GCB2958 |       | 0    |         | 1          | q5            |              | 
| /path/to/reads/B31_W0_Clone2.fasta          | B31       |         | B31     | GCB2958 |       | 0    |         | 1          | phusion       |              | 
| /path/to/reads/B31_W0_Clone3.fasta          | B31       |         | B31     | GCB2959 |       | 0    |         | 1          | phusion       |              | 
| /path/to/reads/B31_W0_Clone4.fasta          | B31       |         | B31     | GCB2960 |       | 0    |         | 1          | phusion       |              | 
| /path/to/reads/B31_W1Blood_C2M1.fasta       | B31       | WT      | B31     | GCB2958 | 1     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31_W1Blood_C2M2.fasta       | B31       | WT      | B31     | GCB2958 | 2     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31_W1Blood_C2M3.fasta       | B31       | WT      | B31     | GCB2958 | 3     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31_W1Blood_C3M1.fasta       | B31       | WT      | B31     | GCB2959 | 1     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31_W1Blood_C3M2.fasta       | B31       | WT      | B31     | GCB2959 | 2     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31_W1Blood_C3M3.fasta       | B31       | WT      | B31     | GCB2959 | 3     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31_W1Blood_C4M1.fasta       | B31       | WT      | B31     | GCB2960 | 1     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31_W1Blood_C4M2.fasta       | B31       | WT      | B31     | GCB2960 | 2     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31_W1Blood_C4M3.fasta       | B31       | WT      | B31     | GCB2960 | 3     | 1    | blood   | 0          | phusion       |              | 
| /path/to/reads/B31_W2Ear_C2M1.fasta         | B31       | WT      | B31     | GCB2958 | 1     | 2    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W2Ear_C2M2.fasta         | B31       | WT      | B31     | GCB2958 | 2     | 2    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W2Ear_C2M3.fasta         | B31       | WT      | B31     | GCB2958 | 3     | 2    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W2Ear_C3M1.fasta         | B31       | WT      | B31     | GCB2959 | 1     | 2    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W2Ear_C3M2.fasta         | B31       | WT      | B31     | GCB2959 | 2     | 2    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W2Ear_C3M3.fasta         | B31       | WT      | B31     | GCB2959 | 3     | 2    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W2Ear_C4M1.fasta         | B31       | WT      | B31     | GCB2960 | 1     | 2    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W2Ear_C4M2.fasta         | B31       | WT      | B31     | GCB2960 | 2     | 2    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W3Ear_C2M1.fasta         | B31       | WT      | B31     | GCB2958 | 1     | 3    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W3Ear_C2M2.fasta         | B31       | WT      | B31     | GCB2958 | 2     | 3    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W3Ear_C2M3.fasta         | B31       | WT      | B31     | GCB2958 | 3     | 3    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W3Ear_C3M1.fasta         | B31       | WT      | B31     | GCB2959 | 1     | 3    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W3Ear_C3M2.fasta         | B31       | WT      | B31     | GCB2959 | 2     | 3    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W3Ear_C3M3.fasta         | B31       | WT      | B31     | GCB2959 | 3     | 3    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W3Ear_C4M1.fasta         | B31       | WT      | B31     | GCB2960 | 1     | 3    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W3Ear_C4M2.fasta         | B31       | WT      | B31     | GCB2960 | 2     | 3    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W3Ear_C4M3.fasta         | B31       | WT      | B31     | GCB2960 | 3     | 3    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W4Ear_C2M1.fasta         | B31       | WT      | B31     | GCB2958 | 1     | 4    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W4Ear_C2M2.fasta         | B31       | WT      | B31     | GCB2958 | 2     | 4    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W4Ear_C2M3.fasta         | B31       | WT      | B31     | GCB2958 | 3     | 4    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W4Ear_C3M2.fasta         | B31       | WT      | B31     | GCB2959 | 2     | 4    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W4Ear_C3M3.fasta         | B31       | WT      | B31     | GCB2959 | 3     | 4    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W4Ear_C4M1.fasta         | B31       | WT      | B31     | GCB2960 | 1     | 4    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W4Ear_C4M2.fasta         | B31       | WT      | B31     | GCB2960 | 2     | 4    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W4Ear_C4M3.fasta         | B31       | WT      | B31     | GCB2960 | 3     | 4    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W5Bladder_C2M1.fasta     | B31       | WT      | B31     | GCB2958 | 1     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31_W5Bladder_C2M2.fasta     | B31       | WT      | B31     | GCB2958 | 2     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31_W5Bladder_C2M3.fasta     | B31       | WT      | B31     | GCB2958 | 3     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31_W5Bladder_C3M1.fasta     | B31       | WT      | B31     | GCB2959 | 1     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31_W5Bladder_C3M2.fasta     | B31       | WT      | B31     | GCB2959 | 2     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31_W5Bladder_C3M3.fasta     | B31       | WT      | B31     | GCB2959 | 3     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31_W5Bladder_C4M1.fasta     | B31       | WT      | B31     | GCB2960 | 1     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31_W5Bladder_C4M2.fasta     | B31       | WT      | B31     | GCB2960 | 2     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31_W5Bladder_C4M3.fasta     | B31       | WT      | B31     | GCB2960 | 3     | 5    | bladder | 0          | phusion       |              | 
| /path/to/reads/B31_W5Ear_C2M1.fasta         | B31       | WT      | B31     | GCB2958 | 1     | 5    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W5Ear_C2M2.fasta         | B31       | WT      | B31     | GCB2958 | 2     | 5    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W5Ear_C2M3.fasta         | B31       | WT      | B31     | GCB2958 | 3     | 5    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W5Ear_C3M1.fasta         | B31       | WT      | B31     | GCB2959 | 1     | 5    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W5Ear_C3M2.fasta         | B31       | WT      | B31     | GCB2959 | 2     | 5    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W5Ear_C3M3.fasta         | B31       | WT      | B31     | GCB2959 | 3     | 5    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W5Ear_C4M1.fasta         | B31       | WT      | B31     | GCB2960 | 1     | 5    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W5Ear_C4M2.fasta         | B31       | WT      | B31     | GCB2960 | 2     | 5    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W5Ear_C4M3.fasta         | B31       | WT      | B31     | GCB2960 | 3     | 5    | ear     | 0          | phusion       |              | 
| /path/to/reads/B31_W5Heart_C2M1.fasta       | B31       | WT      | B31     | GCB2958 | 1     | 5    | heart   | 0          | phusion       |              | 
| /path/to/reads/B31_W5Heart_C2M2.fasta       | B31       | WT      | B31     | GCB2958 | 2     | 5    | heart   | 0          | phusion       |              | 
| /path/to/reads/B31_W5Heart_C2M3.fasta       | B31       | WT      | B31     | GCB2958 | 3     | 5    | heart   | 0          | phusion       |              | 
| /path/to/reads/B31_W5Heart_C3M1.fasta       | B31       | WT      | B31     | GCB2959 | 1     | 5    | heart   | 0          | phusion       |              | 
| /path/to/reads/B31_W5Heart_C3M2.fasta       | B31       | WT      | B31     | GCB2959 | 2     | 5    | heart   | 0          | phusion       |              | 
| /path/to/reads/B31_W5Heart_C3M3.fasta       | B31       | WT      | B31     | GCB2959 | 3     | 5    | heart   | 0          | phusion       |              | 
| /path/to/reads/B31_W5Heart_C4M1.fasta       | B31       | WT      | B31     | GCB2960 | 1     | 5    | heart   | 0          | phusion       |              | 
| /path/to/reads/B31_W5Heart_C4M2.fasta       | B31       | WT      | B31     | GCB2960 | 2     | 5    | heart   | 0          | phusion       |              | 
| /path/to/reads/B31_W5Heart_C4M3.fasta       | B31       | WT      | B31     | GCB2960 | 3     | 5    | heart   | 0          | phusion       |              | 
| /path/to/reads/B31_W5Joint_C2M1.fasta       | B31       | WT      | B31     | GCB2958 | 1     | 5    | joint   | 0          | phusion       |              | 
| /path/to/reads/B31_W5Joint_C2M2.fasta       | B31       | WT      | B31     | GCB2958 | 2     | 5    | joint   | 0          | phusion       |              | 
| /path/to/reads/B31_W5Joint_C2M3.fasta       | B31       | WT      | B31     | GCB2958 | 3     | 5    | joint   | 0          | phusion       |              | 
| /path/to/reads/B31_W5Joint_C3M1.fasta       | B31       | WT      | B31     | GCB2959 | 1     | 5    | joint   | 0          | phusion       |              | 
| /path/to/reads/B31_W5Joint_C3M2.fasta       | B31       | WT      | B31     | GCB2959 | 2     | 5    | joint   | 0          | phusion       |              | 
| /path/to/reads/B31_W5Joint_C3M3.fasta       | B31       | WT      | B31     | GCB2959 | 3     | 5    | joint   | 0          | phusion       |              | 
| /path/to/reads/B31_W5Joint_C4M1.fasta       | B31       | WT      | B31     | GCB2960 | 1     | 5    | joint   | 0          | phusion       |              | 
| /path/to/reads/B31_W5Joint_C4M2.fasta       | B31       | WT      | B31     | GCB2960 | 2     | 5    | joint   | 0          | phusion       |              | 
| /path/to/reads/B31_W5Joint_C4M3.fasta       | B31       | WT      | B31     | GCB2960 | 3     | 5    | joint   | 0          | phusion       |              | 
| /path/to/reads/JD1_Insert.fasta             | JD1       |         | JD1     | GCB2485 |       | 0    |         | 1          | insert        |              | 
| /path/to/reads/JD1_Phusion.fasta            | JD1       |         | JD1     | GCB2485 |       | 0    |         | 1          | phusion       |              | 
| /path/to/reads/JD1_Q5.fasta                 | JD1       |         | JD1     | GCB2485 |       | 0    |         | 1          | q5            |              | 
| /path/to/reads/Kan_Insert.fasta             | kanR      |         |         |         |       |      |         | 1          | insert        |              | 
| /path/to/reads/Kan_Phusion.fasta            | kanR      |         |         |         |       |      |         | 1          | phusion       |              | 
| /path/to/reads/Kan_Q5.fasta                 | kanR      |         |         |         |       |      |         | 1          | q5            |              | 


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