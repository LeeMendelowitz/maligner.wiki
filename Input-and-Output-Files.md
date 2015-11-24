# Maps Files

The Maligner software takes in maps files as input for both query and restriction maps.

The maps file is tab delimited, with one record per line. 
Each record has the following fields:

1. MAP NAME (STRING): A unique identifier for the map.
2. MAP LENGTH (INT): The total length of the map, in base pairs.
3. NUMBER OF FRAGMENTS (INT): The number of fragments in the map.
4. FRAGMENT 1 (INT): The length of the first restriction fragment in the map, in base pairs.
5. FRAGMENT 2 (INT): The length of the second restriction fragment in the map.
... and so on.

Fields 4 onwards provide the ordered listing of restriction fragment lengths in bp units.

For examples of maps files, see the [ecoli_k12_ref.BamHI.maps](https://raw.githubusercontent.com/LeeMendelowitz/maligner/master/examples/ecoli_k12_ref.BamHI.maps) and [contigs.BamHI.maps](https://raw.githubusercontent.com/LeeMendelowitz/maligner/master/examples/contigs.BamHI.maps) in the [examples](https://github.com/LeeMendelowitz/maligner/tree/master/examples) directory.

# Alignment Files

Maligner writes its output to `stdout` as a plain text tab delimited alignment file.  Alignment files can easily be manipulated using common GNU/Linux utilities (`sort`, `grep`, `cut`, etc.) and imported for post-processing in Python or R.

An example of an output alignment file is [contigs_to_ref.aln](https://raw.githubusercontent.com/LeeMendelowitz/maligner/master/examples/contigs_to_ref.aln)  in the [examples](https://github.com/LeeMendelowitz/maligner/tree/master/examples) directory.

Here are the meanings of the columns:


1.  query_map: The name of the aligned query map
1. ref_map: The name of the reference map which the query is aligned to
1. is_forward: 'F' if the query is forward with respect to reference, 'R' if 1.erse
1. query_start: The starting index of the first aligned fragment (0 based)
1. query_end: The ending index of the last aligned fragment + 1 (0 based)
1. ref_start: The starting index of the first reference fragment (0 based) 
1. ref_end: The ending index of the last aligned reference fragment + 1
1. query_start_bp: The starting bp location of the alignment in the query
1. query_end_bp: The ending bp location of the alignment in the query
1. ref_start_bp: The starting bp location of the alignment in the reference
1. ref_end_bp: The ending bp location of the alignment in the reference
1. num_matched_chunks: The number of matched chunks in the alignment. 
1. query_misses: The number of unmatched restriction sites in the query
1. ref_misses: The number of unmatched restriction sites in the reference
1. query_miss_rate: The fraction of unmatched restriction sites in the query
1. ref_miss_rate: The fraction of unmatched restriction sites in the reference
1. total_score: The total alignment score
1. total_rescaled_score: The total alignment score, after rescaling the query to 1. the length of the reference
1. m_score: The M-score of the alignment
1. p_val: The p-value of the alignment from the permutation test (if permutation 1.  is enabled)
1. sizing_score: The sizing score component of the total_score
1. sizing_score_rescaled: The sizing score component of the total_rescaled_score
1. query_scaling_factor: The scaling factor applied to the query fragments so the 1. l interior length of the query matches the length of the reference
1. num_interior_chunks: The number of interior (non-boundary) chunks in the a1. ment
1. score_per_inner_chunk: The total_rescaled_score per interior chunk.
1. chunk_string: The alignment pattern (see below) 
1. score_string: The score components per chunk

### chunk_string

The alignment pattern is given by the `chunk_string` field. The chunk
string is an ordered listing of matched chunks, separated by colons.

#### forward alignment

Here is an example for forward alignments:

0,1,2446,2693,2694,3576;1,2,11551,2694,2696,10481;

 - matched chunk 1: indices (0,1) in query with size 2446 bp and indices (2693,2694) in reference with size 3576 bp. This means fragment 0 in query is aligned to fragment 2693 in reference.

 - matched chunk 2: indices (1,2) in query with size 11551 bp and (2694, 2696) in reference with size 10481 bp. This means fragment 1 in query is aligned to fragments 2694 + 2695 in reference, with one unmatched site in reference.

#### reverse alignment

Here is an example for reverse alignments:

25,26,8656,5924,5925,7490;24,25,17919,5925,5926,16939;

 - matched chunk 1: indices (25,26) in query with size 8656 bp and indices (5924,5925) in reference with size 7490 bp
 - matched chunk 2: indices (24,25) in query with size 17919 bp and (5925, 5926) in reference with size 16939 bp.

For reverse alignments, the chunks are given left to right (forward direction) of reference map, but right to left (reverse direction) of original query map.

### score_string

This is an ordered listing of the alignment score components for each matched chunk in the alignment:

`(query_miss_score, ref_miss_score, sizing_score)`

The lower the score the better, as each component of the scoring function represents an edit cost.