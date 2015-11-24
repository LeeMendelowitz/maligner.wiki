Help is available at the command line for most programs and utilities included with maligner. (See `maligner_dp --help`). Here we include the help messages for `maligner_dp`, `maligner_ix`, and `maligner_vd` for your convenience.

# maligner_dp

```
Usage: maligner dp [OPTION] ... QUERY_MAPS_FILE REFERENCE_MAPS_FILE

 Align the maps in the QUERY_MAPS_FILE to the maps in the REFERENCE_MAPS_FILE
 using dynamic programming.

 Alignment options:
      --reference-is-circular              Treat reference maps as circular. Default: false
      --num-permutation-trials INT         Number of trials for the permutation test.
                                               (Default: 0)
      --no-query-rescaling                 Default: perform query rescaling
      --min-query-rescaling                Do not perform query rescaling if scaling factor less than this. (Default: 0.85)
      --max-query-rescaling                Do not perform query rescaling if scaling factor greater than this. (Default: 1.15)

 Scoring parameters:
      -q,--query-miss-penalty FLOAT        Query unmatched site penalty (Default 18.0)
      -r,--ref-miss-penalty FLOAT          Reference unmatched site penalty (Default 3.0)
      --sd-rate FLOAT                      Standard deviation rate (Default 0.05)
      --min-sd FLOAT                       Minimum standard deviation (bp) (Default 500 bp)n
 Search space parameters:
      --query-max-misses INT               Query max. consecutive unmatched sites (Default 2)
      --ref-max-misses INT                 Reference max. consecutive unmatched sites (Default 5)
      --query-max-miss-rate FLOAT          Max. rate of unmatched sites in the query (Default 0.25)
      --ref-max-miss-rate FLOAT            Max. rate of unmatched sites in the reference (Default 0.50)
      --max-chunk-sizing-error FLOAT       Max. chunk sizing error score for bounding search
                                               space. (Default: Inf)
      --max-alignments-per-reference INT   Max. alignments to report per reference (Default 100)
      --max-alignments INT                 Max. number of alignments to output (Default 10)

 Alignment filters:
      --max-score-per-inner-chunk FLOAT    Report alignments with a score per inner chunk less than this
                                               threshold. (Default: Inf)

 General arguments:
      -h, --help                           display this help and exit
      -v, --version                        display the version and exit
      --score-file FILE                    score-file path. Default: none
      --verbose                            Verbose output

```
# maligner_ix

```
Usage: maligner_ix  [OPTION] ... QUERY_MAPS_FILE REFERENCE_MAPS_FILE
Align the maps in the QUERY_MAPS_FILE to the maps in the REFERENCE_MAPS_FILE
using an index constructed on the reference.

      -h, --help                       display this help and exit
      -v, --version                    display the version and exit
      -u, --unmatched VAL              Maximum number of consecutive unmatched sites in reference
      --rel-error VAL                  Maximum allowed relative sizing error. Default: 0.05
      -a, --abs-error VAL              Minimum sizing error setting. Default: 1000 bp
      -m, --max-match VAL              Maximum number of matches per query. Default: 100
      --min-frag VAL                   Skip query maps with less than min-frag interior fragments. Default: 5
      --ref-is-circular                Reference map(s) are circular. Default: false
      --max-unmatched-rate  VAL        Maximum unmatched site rate of an alignment. Default: 0.50
      --max-score-per-inner-chunk VAL  Maximum score per inner chunk for alignment to be reported. Default: inf


Scoring Function Arguments:
      -q,--query-miss-penalty          Query unmatched site penalty. Default: 18.0
      -r,--ref-miss-penalty            Reference unmatched site penalty. Default: 3.0
      --sd-rate                        Standard deviation rate. Default: 0.05
      --min-sd                         Minimum standard deviation (bp) Default: 500

```

# maligner_vd

```
Usage: maligner vd [OPTION] ... QUERY_MAPS_FILE REFERENCE_MAPS_FILE

 Find partial prefix/suffix alignments of the maps in the QUERY_MAPS_FILE
 to the maps in the REFERENCE_MAPS_FILE using dynamic programming.

 Output options:
      -o, --output-pfx PFX             Output prefix.

 Alignment options:
      --reference-is-circular          Treat reference maps as circular. Default: false
      --num-permutation-trials         Number of trials for the permutation test.
                                           Default: 0
      --no-query-rescaling             Default: perform query rescaling

 Scoring parameters:
      -q,--query-miss-penalty          Query unmatched site penalty
      -r,--ref-miss-penalty            Reference unmatched site penalty
      --sd-rate                        Standard deviation rate.
      --min-sd                         Minimum standard deviation (bp)

 Search space parameters:
      --query-max-misses               Query max. consecutive unmatched sites
      --ref-max-misses                 Reference max. consecutive unmatched sites
      --query-max-miss-rate            Max. rate of unmatched sites in the query
      --ref-max-miss-rate              Max. rate of unmatched sites in the reference
      --max-chunk-sizing-error         Max. chunk sizing error score for bounding search
                                          space. Default: Inf
      --max-alignments-per-reference   Max. alignments to report per reference
      --max-alignments                 Max. number of alignments to output

 Alignment filters:
      --max-score-per-inner-chunk      Report alignments with a score per inner chunk less than this
                                           threshold. Default: Inf

 General arguments:
      -h, --help                       display this help and exit
      -v, --version                    display the version and exit
      --verbose                        Verbose output

```