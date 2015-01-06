The ComBaR indexer program creates indexes of the reference sequences which are need for the ComBaR mapper. The mapper checks for the index and creates it when absent, however is much more efficient to use the indexer: it does not use the GPU and can therefore be run in parallel on many CPUs. 
### Starting the indexer
The indexer is started with the simple command:
* python pypaswas.py --program=indexer contigs.fa references.fa

It with create an index file for each different length of the sequences in _contig.fa_. For example, when _contigs.fa_ contains a sequence of 1000 nucleotides, the indexer creates an index file _sequences.fa.1100.index_

### Running in parallel
There are two ways of running the indexer in parallel. You can for example split up the _contigs.fa_ into several files and run these in parallel. With very large reference sequences, for example with human or dog genomes, it is recommended to put each chromosome in a separate file and process these in parallel. 
For example:
* ls refs/reference_chr*.fa | xargs -P 8 -I{} python  pypaswas.py --program=indexer contigs.fa {}