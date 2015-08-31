This page shows some examples based on the files in the data directory

### Basic aligner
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
IgG2_01, GI3U2RK01AZ78Q_rc|length, 0, 54, 334, 387, 163.0, 43, 9, 5, 57, 2.85964912281, 76, 388, 2.14473684211, 0.420103092784, None
CCTCCAC-CAAGGGCCCATCGGTCTTCCCCCTGGCGCC-CTGCTCCAGGAGCACCTC
||||||| || |.|||||||.|||||||||.||.| || |||||.||..|.||. ||
CCTCCACACA-GAGCCCATCCGTCTTCCCCTTGAC-CCGCTGCTGCAAAAACAT-TC
```
*Explanation:* The first line indicates the ID from file 1 followed by the ID from file 2. The ID has '_rc' added to the name to indicate the hit is in *reverse complement*. The complete list: seq_id, target_id, seq location start, seq location end,
                                  target location start, target location end, score, matches,
                                  mismatches, gaps,
                                  alignment length, score / alignment length,
                                  seq length, target length,
                                  score / seq length,
                                  score / target length, None 

