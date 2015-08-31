This page shows some examples based on the files in the data directory

### Basic aligner
With the following command pyPaSWAS will perform a sequence alignment on the isotypes (isotypes.fa) to the 454 reads in the Ig454.fa file. It uses the *CPU* and the output will be in isotypes.txt in text format:

* python pypaswas.py data/isotypes.fa data/Ig454.fa -o data/isotype.txt

Input:

```
>IgG1
CCTCCACCAAGGGCCCATCGGTCTTCCCCCTGGCACCCTCCTCCAAGAGCACCTCTGGGGGCACAGCGGCCCTGGG
```


