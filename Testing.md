This post shows how you can test pyPaSWAS on your hardware. The repository contains a data folder with small data sets. R markdown scripts are available to reproduce the test results as shown in the paper and also to create your own.

# Running a basic set

First step is to check alignments can be produced for two files. After running the example, _speed.txt_ should contain an alignment. If not, check the _timings/test.log.txt_ for more information on what went wrong.

The data directory contains a basic bash script _runPerformanceTests.sh_ with all the commands listed.

## CPU example

```
python pypaswas.py --loglevel=info -M BLOSUM80 data/canisLupusAnkyrin.fasta data/canisLupusAnkyrinPRED.fasta_10.fasta  \
	-L data/test.log.txt --device_type=CPU --platform_name=Intel --framework=OpenCL -o speed.txt
```

## GPU Example

```
python pypaswas.py --loglevel=info -M BLOSUM80 data/canisLupusAnkyrin.fasta data/canisLupusAnkyrinPRED.fasta_10.fasta \ 
	-L data/test.log.txt --device_type=GPU --platform_name=NVIDIA --framework=CUDA -o speed.txt
```

# Getting the timing information

pyPaSWAS reports the amount of time spent on the SW alignments in the log file. The line looks like this:

```
2017-10-13 13:41:43,993 - INFO - Time spent on Smith-Waterman > 1.49753093719
```

The timing information can be extracted from this file with a script in your language of choice. Be aware that you clear the log file when performing more than one timing experiment using the same log file. Each process appends information to the log file: it will not be overwritten and timing numbers will therefore be skewed.

# Processing all files

To run timing tests on all protein files, use a for loop to process the files.

## CPU, OpenCL code optimized for CPU

```
for i in `ls data/*fasta_*.fasta`; do echo $i; \
	python pypaswas.py --loglevel=info -M BLOSUM80 data/canisLupusAnkyrin.fasta $i -L $i.CPU.log.txt \ 
	--device_type=CPU --platform_name=Intel --framework=OpenCL -o speed.txt; done
```

## CPU, OpenCL code optimized for CPU, single core

```
for i in `ls data/*fasta_*.fasta`; do echo $i; \ 
	python pypaswas.py --loglevel=info -M BLOSUM80 data/canisLupusAnkyrin.fasta $i -L $i.CPUSingle.log.txt \ 
	--device_type=CPU --number_of_compute_units=1 --platform_name=Intel --framework=OpenCL -o speed.txt ; done
```

## CPU, OpenCL code optimized for GPU

```
for i in `ls data/*fasta_*.fasta`; do echo $i; \ 
	python pypaswas.py --loglevel=info -M BLOSUM80 data/canisLupusAnkyrin.fasta $i -L $i.CPUocl.log.txt \ 
	--device_type=CPU --platform_name=Intel --framework=OpenCLforceGPU -o speed.txt ; done
```

## CPU, OpenCL code optimized for GPU, single core

```
for i in `ls data/*fasta_*.fasta`; do echo $i; \ 
	python pypaswas.py --loglevel=info -M BLOSUM80 data/canisLupusAnkyrin.fasta $i -L $i.CPUoclSingle.log.txt \ 
	--device_type=CPU --number_of_compute_units=1 --platform_name=Intel --framework=OpenCLforceGPU -o speed.txt ; done
```


## GPU, OpenCL

```
for i in `ls data/*fasta_*.fasta`; do echo $i; \ 
	python pypaswas.py --loglevel=info -M BLOSUM80 data/canisLupusAnkyrin.fasta $i -L $i.GPUOpenCL.log.txt \ 
	--device_type=GPU --platform_name=NVIDIA --framework=OpenCL -o speed.txt ; done
```

## GPU, CUDA

```
for i in `ls data/*fasta_*.fasta`; do echo $i; \ 
	python pypaswas.py --loglevel=info -M BLOSUM80 data/canisLupusAnkyrin.fasta $i -L $i.GPUCUDA.log.txt \ 
	--device_type=GPU --platform_name=NVIDIA --framework=CUDA -o speed.txt ; done
```

# Gap extension penalty

To test performance of your computer using a gap extension penalty, add, for example, _-g -1_ to each of the lines above. The folder 'gapExtensionTest' in the data folder contains an example performance run.

# R Markdown reports

In the data directory, three sub-directories with test results are present. _desktop_ contains the performance tests on a normal desktop PC. _laptop_ contains the timing results on a high-end laptop and _gapExtensionTest_ contains the timing results of comparing normal Smith-Waterman with the SW using a gap extension penalty. 

The data directory and all subdirectories contain a R Markdown script to generate a PDF report. You can use the main _performance.Rmd_ as a template for your report. If you use the _runPerformanceTest.sh_ shell script, the log files already have the correct names.


