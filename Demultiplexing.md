The PacBio Sequel enables pooling of samples by barcoding them. By adding a 16-mer to the DNA fragments it is possible 
to separate the samples after sequencing based on these barcodes. This way several organisms can be sequenced using a single SMRTCell.
PacBio has a set of up 384 barcode sequences and a standard 96-wells plate with 96 different barcodes.

Using the SMRTLink portal we had much difficulty in separating the samples using 10 to 14 barcodes. In this wiki page we will show how this affected our de novo assemblies and 
how we can use pyPaSWAS to overcome these problems.

I am aware that **PacBio recently suggested a preferred set of 16 barcode sequences**. We will test these later but we already had many SMRTCells sequenced using a mix of other barcodes. 

# Data set

For this experiment we had 10 different fungi barcoded and sequenced using 3 SMRTCells (~15Gb). For each of the samples we also have Illumina HiSeq data.

# SMRTLink demultiplexing

The 10 barcodes were added to the SMRTLink portal and used in demultiplexing. Based on these demultiplexed read sets we were not able to create hybrid assemblies using (Sparse/DBG2OLC)[https://github.com/yechengxi/DBG2OLC]. To see what happened (Canu)[https://github.com/marbl/canu] was used to create a *de novo* assembly of the PacBio data only. The resulting assembly was too big: 60MB versus the expected 45MB.

The mummerplot of this Canu-assembly (y-axis) versus the HiSeq-only assembly of the expected organism looks like this:

![Canu assembly versus target species](images/canu_assembly_target.png){:height="500px" width="500px"}

This is a wrong assembly which will become more clear when we compare the Canu assembly with two other strains in the same SMRTCell:

![Canu assembly versus species A](images/canu_assembly_speciesA.png){:height="500px" width="500px"}
 
![Canu assembly versus species B](images/canu_assembly_speciesB.png){:height="500px" width="500px"}

It appears that the Canu assembly is mix of two other samples in the read set. Hence the demultiplexing mixed up our samples.

#PyPaSWAS demultiplexing

The 10 barcodes were aligned to all the subreads from the SMRTCell with pyPaSWAS. As the barcode is attached to the SMRTBell adaptor, the barcode should be at the start or end of the read. The barcode with the highest alignment score with a particular read is selected using the `demultiplex.py` script. This script outputs for each barcode a separate file with the reads and a _notAssigned.fasta_ for the reads with no detectable barcode.

Using one of the samples to create a _de novo_ assembly using Canu we now get an assembly with the expected genome size of ~45MB and an N50 of ~0.5MB. 

The mummerplot comparing it to the HiSeq assembly:

![Canu assembly versus target](images/pypaswas_canu.png){:height="500px" width="500px"}

The (SPades)[http://bioinf.spbau.ru/spades] hybrid assembly results in an assembly with an n50 of ~2.5MB and looks like this:

![SPades assembly versus target](images/pypaswas_spades.png){:height="500px" width="500px"}

#Conclusion

We tested pyPaSWAS on several data sets using many different barcode sequences. The results as shown here reproduced for all these data sets: the reads are assigned to the right samples with a very low number of false positives/negatives. 

#Workflow

The SMRTCells were processed on a single GPU taking about a hour per SMRTCell using the CUDA setup. The recent pyPaSWAS update should make the OpenCL version about 3 times faster. The workflow:

## Convert subreads bam to fasta:

```bash
ls *.bam | xargs -I{} -P 4 bamtools convert -format fasta -in {} -out {}.fasta
```

## Split files to multiple fasta files for faster processing:

```bash
ls *.fasta | xargs -I{} -P 4 python ~/pyPaSWAS/scripts/splitFile.py {} 10000
```

## Run pyPaSWAS:

```bash
ls *fasta*.fasta | xargs -I{} -P 4 python ~/pyPaSWAS/pypaswas.py -o {}.txt -O F pacbio_barcodes.fasta {} --loglevel=debug --framework=CUDA -L log.txt 
```

## Demultiplex reads:

```
ls *fasta*fasta| xargs -I{} python ~/pyPaSWAS/scripts/demultiplex.py {}.txt {}
```

## Remove files:

```bash
rm *fasta*fasta *fasta*fasta.txt 
```







   