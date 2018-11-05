# Q&A from the origin
## 1. [Convergence of Arabic Examples (BUG?)](https://sourceforge.net/p/rnnl/discussion/1183965/thread/6b24d13a/#3d01)
Environment:
```
RNNLIB (version 2011-01-06) on a ubuntu 11.04 i5T2500K machine
netcdf 2.8-1.2.build2
python-scientific-2.8-1.2.build2
python-sci-tools 0.8-1
python-sci-py 0.8.0+dfsg1-1ubuntu11
python-imaging 1.1.7-2build2 (PIL)
```
**Q:** It seems that the arabic-online/offline example do not converge (label error ~96%)(using given configs).
Is this a bug? I also tested the code with some old IAM-OnDb dataset (only 10 samples), which does not seem to work either. (btw. these samples are perfectly classified with some old BLSTM connectionist code partly written on my own after ~13epochs).
Has anybody got the same results on the Arabic examples?

**A:** I tested Arabic samples successfully. 

## 2. [How to use xml instead of netcdf](https://sourceforge.net/p/rnnl/discussion/1183965/thread/6b24d13a/#7843)
**Q:** I am going to test rnnlib from IAM-DB or IAM-onDB.
But I don't know how I can testing rnnlib from xml format.
Could you teach me about that?
Do I have to make .config file from .xml  file?
I already tested example arabic-online/offline by using netcdf.
And I installed netcdf, python-scientific, sci-tool, sci-py, imaging.

**A:** You need to insert a new XML reader to read sequence and push into vector of DataSequence as in NetcdfDataset.hpp.

## 3. [How to prepare data for following kind of data](https://sourceforge.net/p/rnnl/discussion/1183965/thread/a2f45918/#ef0a)
**Q:** I need your help to know how to script rnn for following kind of data:
I have 'n' (say 10) text files of data. 
Each file have 360 rows and 3 columns i.e. (feature dimension is = 3)
e.g. 
```
1 2 3;
2 3 4;
5 6 7;
........;
........;
```
i have corresponding 'n' (here 10) text files which contain a label for each data file. 
```
'circle'
'square'
'cone'
.........;
.........;
```
Please help me to model this problem to input to rnnlib.

**A:** 

## 4. [Regarding top 5 % choice to test data with using rnnlib](https://sourceforge.net/p/rnnl/discussion/1183965/thread/2f18872b/#8ecb)
**Q:** Please help me finding how to configure rnn to test the data using top 5% choice. it defaults gives results with top 1% i think.

**A:** Do you consider top-1 and top-5 results? In case of sequence classification task, RNNLIB only output top-1 result as default. To get all probabilities, you could use `--verbose True`

## 5. [Generate posterior probabilities](https://sourceforge.net/p/rnnl/discussion/1183965/thread/7c97cfc3/#56a8)
**Q:** How do we generate posterior probabilities of given features from the given 'save' files?

**A:** TBA

## 6. [Help with installation (clang)]()
**Q:** I'm trying to get things going with rnnlib and I'm having a hard time; I've installed all the dependencies successfully, but I'm running into several compiling errors with rnnlib, while compiling with clang on Mac OSX 10.10. Some of them are just a matter of moving parts of code above or below; but I don't seem to be able to solve all troubles. I've come across a few posts giving some instruction on how to patch things up for gcc, but nothing about clang.
Is there any clang-ready rnnlib release? Does anybody has a hint to point me in the right direction?

**A:** 