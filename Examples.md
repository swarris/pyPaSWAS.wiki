This page shows some examples based on the files in the data directory

### Basic aligner with DNA sequences
With the following command pyPaSWAS will perform a sequence alignment on the isotypes (isotypes.fa) to the 454 reads in the Ig454.fa file. It uses the *CPU* and the output will be in isotypes.txt in text format:

* python pypaswas.py data/isotypes.fa data/Ig454.fa -o data/isotype.txt

Input 1:
```
>IgG1
CCTCCACCAAGGGCCCATCGGTCTTCCCCCTGGCACCCTCCTCCAAGAGCACCTCTGGGGGCACAGCGGCCCTGGG
```
Input 2:
```
>GI3U2RK01BERMC|length 425|VstartOffset 6|VremovalOffset 24
gtgaagaagcctggggcctcagtgaaggtctcctgcaaggcttctggatacaccttcacccgctactatatccactgggtgcgacaggcccctggacaagggcttgagtggatgggatgggtcaaccctaacagtggtgccacacactatgcacagaggtttcagggcagggtcgccatgaccagggacacgtccatcggcacagcctacatggatctgagcagactgagatctgacgacacggccgtgtattactgtgcgagagacggagcggtcgttagtatctacgggcccgactactggggccagggaaccctggtcaccgtctcctcagcctccacacagagcccatccgtcttccccttgacccgctgctgcaaaaacattcacgcac
```
Output:
```
IgG1, GI3U2RK01BBG9J|length, 0, 54, 347, 401, 158.0, 43, 9, 6, 58, 2.72413793103, 76, 408, 2.07894736842, 0.387254901961, None
CCTCCAC-CAAGGGCCCATCGGTCTTCCCCCTGGCACCCTC--CTCCAAGAGCACCTC
||||||| || |.|||||||.|||||||||.|.| ||||.|  ||.|||.|.||. ||
CCTCCACACA-GAGCCCATCCGTCTTCCCCTTCG-ACCCGCTGCTGCAAAAACAT-TC
```
*Explanation:* The first line indicates the ID from file 1 followed by the ID from file 2. The complete list: 

seq_id, target_id, seq location start, seq location end,
                                  target location start, target location end, score, matches,
                                  mismatches, gaps,
                                  alignment length, score / alignment length,
                                  seq length, target length,
                                  score / seq length,
                                  score / target length, None 

To get *SAM* output, use: 
* python pypaswas.py data/isotypes.fa data/Ig454.fa -o data/isotype.sam --outputformat=SAM
Output:
```
IgE	0	GI3U2RK01AVIHF|length	355	255	12=1D3=1X1I15=	*	0	0	CCTCCACACAGAGCCCATCCGTCTTCCCCTTG	*	AS:i:137	AD:f:0	RS:f:4.28125	BS:f:4.15151515152	QC:f:1.0	QI:f:0.9375
```
This is a standard SAM output. See wiki page [Additional SAM fields](https://github.com/swarris/pyPaSWAS/wiki/Additional-SAM-fields) for more information.

*Note*: pyPaSWAS uses the SeqRecord ID as given by BioPython. This means that everything after the first space will be removed. 
