With pyPaSWAS it is possible to use any scorings matrix. The matrix does have to have the following attributes:
* it is sorted alphabetically: the score of 'A' vs. 'B' needs to be value[0][1]
* it needs to be exactly 26x26, even though the sequences do not use all 26 letters.
* other characters than the 26 letters are not allowed.

Note: be careful with blosum matrices etc: these are usually not sorted and do not have all 26 letters. 

### New matrix object
The file [pyPaSWAS/Core/Scores.py](https://github.com/swarris/pyPaSWAS/blob/master/pyPaSWAS/Core/Scores.py) contains the classes for the scorings matrices. One way of working is to make an exact copy of the Blosum62Score class. Next, change the labeling in the constructor and give it a unique name in _set_score_type. The _create_matrix method contains the matrix values. 
The _set_scoring_matrix method in [pyPaSWAS/pypaswasall.py](https://github.com/swarris/pyPaSWAS/blob/master/pyPaSWAS/pypaswasall.py) selects the scorings matrix based on the name in the configuration. Add yours to the selection, for example 'myMatrix'. Also add your matrix name to the import line at the top of the file (from pyPaSWAS.Core.Scores import BasicScore, CustomScore, DnaRnaScore, Blosum62Score, Blosum80Score) 
Now you can use it:
* python pypaswas.py -M myMatrix myseq1.fa myseq2.fa
 