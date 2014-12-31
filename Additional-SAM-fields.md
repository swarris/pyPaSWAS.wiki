The SAM output contains several additional fields. These fields can be used for filtering afterwards, when for example you need the best hit, hits above a certain score, etc. It is recommended to keep the filtering settings when running pyPaSWAS lower than expected: it is usually faster to filter afterwards then to rerun the application with other settings.

| Field | Value | Meaning | Description |
| ----- | ----- | ------- | ----------- |
|AS:i:| int | Alignment Score| Smith-Waterman score of the alignment |
|AD:f:| float | Alignment Distance | ComBaR distance of the seed to the sequence |
|RS:f:| float | Relative Score | Alignment score divided by the length of the shortest of the two sequences|
|BS:f:| float | Base Score | Alignment score divided by the length of the alignment|
|QC:f:| float | Query Coverage | Fraction of the query (file 1) covered by the alignment |
|QI:f:| float | Query Identity | Fraction of matches within the alignment of the query (file 1) |

### Notes
* **AD** is part of the experimental ComBaR program. This value will be 0.0 for all other programs
* With Smith-Waterman alignments there is no distinction between the two sequences: A vs B will give the same results as B vs A. It is, however, common to speak of query and target sequences. With pyPaSWAS, the sequences in **file 1** are considered to be **query** sequences and the sequences in **file 2** are the **target** sequences.  
* **RS**: a relative score with the value of the score of a match, for example 5.0, means that the shortest sequence has a perfect match with longer sequence of the two. However, **QC** and **QI** are based on the query sequence (file 1), and this sequence is not necessarily the shortest of the two.

### Examples
Filtering based on these fields with tools such as grep are relatively easy. For example to get all hits with a high relative score:

grep 'RS:f:4\.[5-9]' hits.sam 

Or to get all hits with a score of 1000 or higher:

grep 'AS:i:[0-9]\{4,6\}' hits.sam
   