The ComBaR mapper uses an index (file) created based on a set of reference sequences. From this index seeding locations are determined and the query is aligned to the reference(s) on these locations using the pyPaSWAS Aligner. All Aligner options, such as query coverage and relative score, are also available for the mapper program.
The indices are calculated on-the-fly on the parallel device. So no additional storage is required to store for example index files.

### Usage
Usage of the ComBaR mapper difference only on two points:
* python pypaswas.py --program=mapper --maximum_distance=0.08 contigs.fa references.fa

The option --maximum_distance gives the maximum allowed distance for a location to be identified as seed. 