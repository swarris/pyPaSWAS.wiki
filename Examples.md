This page shows some examples based on the files in the data directory

### Aligning DNA sequences
With the following command pyPaSWAS will perform a sequence alignment on the isotypes (isotypes.fa) to the 454 reads in the Ig454.fa file. It uses the *CPU* and the output will be in isotypes.txt in text format:

* python pypaswas.py data/isotypes.fa data/Ig454.fa -o data/isotype.txt

Input 1 example:
```
>IgG1
CCTCCACCAAGGGCCCATCGGTCTTCCCCCTGGCACCCTCCTCCAAGAGCACCTCTGGGGGCACAGCGGCCCTGGG
```
Input 2 example:
```
>GI3U2RK01BERMC|length 425|VstartOffset 6|VremovalOffset 24
gtgaagaagcctggggcctcagtgaaggtctcctgcaaggcttctggatacaccttcacccgctactatatccactgggtgcgacaggcccctggacaagggcttgagtggatgggatgggtcaaccctaacagtggtgccacacactatgcacagaggtttcagggcagggtcgccatgaccagggacacgtccatcggcacagcctacatggatctgagcagactgagatctgacgacacggccgtgtattactgtgcgagagacggagcggtcgttagtatctacgggcccgactactggggccagggaaccctggtcaccgtctcctcagcctccacacagagcccatccgtcttccccttgacccgctgctgcaaaaacattcacgcac
```
Output example:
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

Output example:
```
IgE	0	GI3U2RK01AVIHF|length	355	255	12=1D3=1X1I15=	*	0	0	CCTCCACACAGAGCCCATCCGTCTTCCCCTTG	*	AS:i:137	AD:f:0	RS:f:4.28125	BS:f:4.15151515152	QC:f:1.0	QI:f:0.9375
```
This is a standard SAM output. See wiki page [Additional SAM fields](https://github.com/swarris/pyPaSWAS/wiki/Additional-SAM-fields) for more information.

*Note*: pyPaSWAS uses the SeqRecord ID as given by BioPython. This means that everything after the first space will be removed. 
### Aligning Protein sequences
For this example the Ankyrin repeat protein set from *Canis lupus familiaris* was downloaded from NCB. Search for: '(Ankyrin repeat canis) AND "Canis lupus familiaris"[porgn:__txid9615]' in the protein database.
Start the alignment with:
*  python pypaswas.py -M BLOSUM80 -o data/ankyrin.txt data/canisLupusAnkyrin.fasta data/canisLupusAnkyrinPRED.fasta

Input 1 example:
```
>gi|50978644|ref|NP_001003018.1| ankyrin repeat and SOCS box protein 17 [Canis lupus familiaris]
MSKSSKLCRKTSCPRSNIFCNLIDKIVKRPSLQFLGQWGYHCYEPRIYRTLAKILRYVDLDGFDILLSDY
IAFVEKSGYRFELNFNLEFTEICVNTILYWVFARKGNPDFVELLLKKTKDYVQDRSCNLALIWRTFTPVY
CPSPLSGITPLLYVAQTRQSNILKILLQYGILEREKNPINIVITILLYPSRVRIMVDHELVDIQEDAKTC
LVLCSRVLSAISIREIETQLSLGRRPIISNWLDYIPSTRYKDPCELSHLCRITIRAQLLTNNMLPNGIFS
LQIPXRLQKYLNLES
```

Input 2 example:
```
>gi|545560947|ref|XP_005642473.1| PREDICTED: ankyrin repeat domain-containing protein 26-like, partial [Canis lupus familiaris]
MVKLLVDQKCQVNLCDEENRTALMKAIEYDEVECARFLLEHGADPNIMDNEGNTALHYATLMENLPMAEK
LLLHKADIEAKNKDGFTPLLLAANENKEDMATILMEEGANVNAVDNAK
```

Output example:
```
gi|72255557|ref|NP_001026801.1|, gi|545503682|ref|XP_005622136.1|, 7, 183, 18, 178, 392.0, 75, 75, 38, 188, 2.08510638298, 225, 184, 1.74222222222, 2.13043478261, None
PAAGMSRPLDTSLRLKTFSSKSEYQLVVNAVCKLQES-GFYWSAVT-GGEANLLLSAEPAGTFLIRDSSDQRH-FFTLSVKTQSG-TKNLRIQCEGGSFSLQSDPRSTQPVPRFDCVLKLVHHYMPPPGAPSFPAPPTEPSSEVSEQPPSQPLPGNPPR-RAYYIYSGGE---KIPL--VLSRP-LSS
|||  . |.||..|  ||.|..||.....| ..|.|. ||||.... .| |...|.|||.||||.|||. ||. ||.||||..|| | ..|.....|.|.|  | .|...   |||...|..||...| .....||... . .|  .| .|.|...  | .|. .  |.|   .|||  || |. |||
PAA--A-PGDTHFR--TFRSQAEYRRITRA-SALLEACGFYWGPLNVHG-AHERLRAEPVGTFLVRDSR-QRNCFFALSVKMASGPT-SIRVHFQAGRFHL--D-GSRES---FDCLFELLEHYVAAP-RRMLGAPLRQ-R-RV--RP-LQELCRQ--RIVAT-V--GRENLARIPLNPVL-RDYLSS
```

