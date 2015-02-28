# Parsing Alignments

Alignments are made by:
 - storing reference in the forward direction.
 - storing reference in both forward and reverse direction.

The core alignment functions represent restriction maps as an ordered `vector` of `int`'s. The alignment's are built by an ordered listing of `MatchedChunk`'s, which has a query `Chunk` matched to a ref `Chunk`. Each `Chunk` is simply a start & end index into the restriction map `vector`. 

The `AlignTask` stores whether the query restriction map is forward or not. The indices of the query `Chunks` are initially computed with respect to the raw int vector. If the query restriction_map is reverse, the indices are with respect to the reversed restriction map `vector`. Therefore, before outputting a reverse alignment, the indices of the query chunks are remapped to the indices of the original query in the forward orientation.

In the alignment itself, the `MatchedChunk`'s representing the alignment are always presented in the forward orientation of the reference.

Here is an example in terms of `chunk_strings`'s, where are in the output alignment file.

### Case 1: Query is a aligned in forward direction

Here is an example of a chunk string:

0,1,2446,2693,2694,3576;1,2,11551,2694,2696,10481;

 - matched chunk 1: indices (0,1) in query with size 2446 bp and indices (2693,2694) in reference with size 3576 bp
 - matched chunk 2: indices (1,2) in query with size 11551 bp and (2694, 2696) in reference with size 10481 bp.


### Case 2: Query is aligned in reverse direction

25,26,8656,5924,5925,7490;24,25,17919,5925,5926,16939;...

 - matched chunk 1: indices (25,26) in query with size 8656 bp and indices (5924,5925) in reference with size 7490 bp
 - matched chunk 2: indices (24,25) in query with size 17919 bp and (5925, 5926) in reference with size 16939 bp.

So the chunks are given forward in reference (because reference coords are increasing), and reverse in the query.