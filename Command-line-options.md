# Usage: pypaswasall [options] FILE_1 FILE_2

This program performs a Smith-Waterman alignment of all sequences in FILE_1
against all sequences in FILE_2. Both files should be in the fasta format.

## Options:
-h, --help            *show this help message and exit*

### Options that affect the general operation of the program:
| Short option | Long option | description |
| ------------ | ----------- | ----------- |
| -L FILE | --logfile=FILE | log events to FILE*
| | --loglevel=LOGLEVEL | log level. Valid options are DEBUG, INFO, WARNING, ERROR and CRITICAL
| -o OUT_FILE | --out=OUT_FILE |The file in which the program stores the generated output. Defaults to ./output|
| | --outputformat=OUT_FORMAT | The format of the file in which the program stores the                      generated output. Available options are TXT and SAM.Defaults to txt|
| -p PROGRAM | --program=PROGRAM | The program to be executed. Valid options are "aligner", "trimmer", "indexed" and "mapper" (last two are experimental)|
| -1 FILETYPE1 | --filetype1=FILETYPE1 | File type of the first file. See bioPython IO for available options |
| -2 FILETYPE2 | --filetype2=FILETYPE2  | File type of the second file. See bioPython IO for available options |
| -O OVERRIDE_OUTPUT | --override_output=OVERRIDE_OUTPUT | When output file exists, override it (T/F) |
| -c CONFIG_FILE| --configfile=CONFIG_FILE | Give settings using configuration file|