The GenomePlotter allows you to create a 3D data structure on the similarity between DNA sequences. It uses the indexing methodology of the[ComBaR Mapper](https://github.com/swarris/pyPaSWAS/wiki/ComBaR:Mapper)] to calculate the distance between each consecutive window. The output is a sparse data set with for each genomic locations the distance value. This allows for high resolution 'dot plots' to find repeat regions and other structural variances between genomes when using a short window and for a quick scan of highly similar genomes with a long window, It uses the parallel device (GPU, CPU or accelerator) to calculate the distances with either CUDA or OpenCL.

### Command line options
The program is available through 
* python pypaswas.py --program=plotter --outputformat=plot --maximum_distance=0.04 --window_length=100 genomeA.fa genomeB.fa 

### Output
The output consists of a tab-delimited text file with the following structure:

|sequence ID from genomeA.fa|sequence ID from genomeB.fa| coordinate A | coordinate B | Distance|

The output is sparse: only points below threshold are presented.

    