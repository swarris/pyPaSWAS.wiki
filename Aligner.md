The aligner program is the default program when running pyPaSWAS. It will align all the sequences from file 1 to the sequences in file 2. pyPaSWAS is able to align all types of sequences. The characters are processed case insensitive: 'A' vs. 'a' is a match. 

### Basic DNA/RNA alignment
A basic call to pyPaSWAS looks like this:
* python pypaswas.py contig1.fa contig2.fa

This command will align the sequences from the two files and output it in text format to 'out.txt'.

### Changing output
pyPaSWAS can also be set to give SAM output. This works only for DNA and RNA sequences.
* python pypaswas.py contig1.fa contig2.fa -o hits.sam --outputformat=SAM

### Logging
The default setting for logging is outputting data to stderr. In some cases it is convenient to get more information and output it to file:
* python pypaswas.py contig1.fa contig2.fa -L error.txt --loglevel=debug

### Protein alignment
Currrently pyPaSWAS supports protein alignments with the Blosum 62 matrix:
* python pypaswas.py myAA.faa product.faa -M BLOSUM62 -o hits.txt 

Note: SAM output is not supported. 

### Overriding default settings
In pyPaSWAS/Core/cfg/defaults.cfg the default settings for pyPaSWAS are stored. These settings can be edited in this file but also changed directly through the command line. See the [command line options wiki page](https://github.com/swarris/pyPaSWAS/wiki/Command-line-options) for all available options. 
For example, this is the way to change the scoring for DNA/RNA sequence alignment:
* python pypaswas.py contig1.fa contig2.fa -r 3.0 -q -3.0 -G -1.0

### Getting more hits per alignment
One the benefits of pyPaSWAS is, that it will produce more hits per alignment. When for example a sequence contains the other sequence twice, both hits will be in the output. By default, this happens only when the score of the hits are exactly the same. In many cases, for example when trying to identify repeats regions, the hits are never exactly the same. Hence, this behavior can be changed by lowering 'low_limit_score'. By settings 'low_limit_score' to for example 0.95, all hits with a score of (max score) * 0.95 will also be reported:
* python pypaswas.py contig1.fa contig2.fa --llimit=0.95  
  
### No or too few hits
There are many settings which will affect the number of hits produced. Most importantly, the filter setting 'filter_factor' defines the minimum score a hit needs the have to be traced back and added to the hit list. For perfect matches, this value needs to be 1.0, which is of course not very handy when calculating a local alignment. For example: with a match score of 5.0 and a sequence of 100 nucleotides the maximum score (perfect match) is 500. Setting filter_factor to 0.90, all hits with a score of 0.90 * 500 = 450 are considered for traceback. When settings this value very low, many hits are considered, which can take a significant amount of time.    
It can also be helpful to turn on debugging (--loglevel=debug). The following messages in the log file point to possible problems:
* **WARNING - 2 sequence(s) removed with length > limit_length (1000bp)** Your sequences are longer than expected. Try using --limit_length with a higher value. Please note: the maximum length of the sequences is limited by the available memory on the GPU. 
* **DEBUG - Hit Contig0_b -vs- Contig0_a does not meet filter requirement** One of the filter settings, such as query coverage, base score, etc, is too strict.
* **DEBUG - Number of starting points is: 0.** The minimum allowed score ('filter_factor') is too high to initiate a traceback. Try lowering the 'filter_factor' setting. 
