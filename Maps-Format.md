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

