VAST employs a novel alignment strategy (see [Verhey et. al., 2017](https://doi.org/10.1111/mmi.13873)) to ensure that antigenic variants produced through segmental recombination can be traced in a consistent and unbiased way.

![Alignment Method](https://github.com/verheytb/vast/blob/master/images/alignments.png)

The silent cassette sequences are first aligned to the reference using the Smith-Waterman algorithm. The following alignment scoring system is used:
- match = 1
- mismatch = -1
- gap open = -2
- gap extension = -1

# Aligning silent cassettes


# Mapping sequences