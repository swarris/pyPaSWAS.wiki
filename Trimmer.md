The trimmer program is useful when the hits need to be removed (trimmed) from target sequences, for example when:
* removing adapter sequences from sequencing reads
* removing repeat regions from genomic sequences
* removing ID tags from sequences

The benefit of using Smith-Waterman for these applications is that you have full control over the allowed errors (mismatches, insertions or deletions) in the hit. Degenerated tags or mutated repeat regions are still identifiable this way.  

The output of this program contains all changed target sequences. Unaffected sequences are not part of the output. 
Run the program using the following command line:
* python pypaswas.py --program=trimmer -o affected.fa --outputformat=trimmedFasta barcodes.fa sequences.fastq -2 fastq 

