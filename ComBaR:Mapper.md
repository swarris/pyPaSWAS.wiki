The ComBaR mapper uses an index (file) created based on a set of reference sequences. From this index seeding locations are determined and the query is aligned to the reference(s) on these locations using the pyPaSWAS Aligner. All Aligner options, such as query coverage and relative score, are also available for the mapper program.
The mapper will check for available index files. If an index file is missing a new file will be created on the fly. You can create the index files in advanced by using the [ComBaR:Indexer](https://github.com/swarris/pyPaSWAS/wiki/ComBaR:Indexer)

### Usage
Usage of the ComBaR mapper difference only on two points:
* python pypaswas.py --program=mapper --maximum_distance=0.08 contigs.fa references.fa

The option --maximum_distance gives the maximum allowed distance for a location to be identified as seed. 