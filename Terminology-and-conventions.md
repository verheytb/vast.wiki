### Left-justified alignments
Smith-Waterman alignment of two sequences often results in multiple equivalently-scoring alignments. In VAST, alignments are represented as *mappings*, which is a list of insertions, deletions, and substitutions required to transform a reference sequencing to the read being mapped to it. Each sequence therefore has multiple mappings. Often, these mappings differ because of repetitive sequence, where a gap or insertion of a repeat can be located in multiple positions. Left-justification is the process of selecting the mapping that is left-justified: ie., the mapping with the most sequence density towards the left end of the read. In VAST, left-justification is achieved by selecting the mapping that has the the insertions closest to the beginning of the read, and the deletions closest to the end of the read.

### Map distance
The map distance is a number representing the distance between any two [mappings](https://github.com/verheytb/vast/wiki/Terminology-and-conventions#mapping). For mappings *m*<sub>1</sub> and *m*<sub>2</sub>,

### Mapping
A mapping is a particular alignment of a sequence to the reference sequence, and can be represented as a list of insertions, deletions, and substitutions required to transform the reference into that sequence.
