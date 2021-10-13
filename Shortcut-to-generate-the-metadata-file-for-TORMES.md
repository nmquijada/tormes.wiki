Learning how to generate the required metadata (and similar) files for the different tools we are using nowadays can be sometimes exhausting... Additionally, the generation of these metadata files by using some external software (such as Excel in Windows) might lead to incompatibility issues when running TORMES in a Linux environment.  

*Just as a small tip: if you are willing to use Excel for the generation of the metadata, copy all those fields from the Excel file into a notepad, save it as "txt" and then use it in Linux.*  

<br>

In this small tutorial, some BASH commands will be performed to quickly generate a metadata file to be used in TORMES.

Imagine you have all your reads placed in a directory called "raw-reads", that you can list with ```ls raw-reads``` and will output the name of the files included in such directory:
```
Sample-1_R1.fastq.gz  Sample-2_R2.fastq.gz  Sample-4_R1.fastq.gz  Sample-5_R2.fastq.gz  Sample-7_R1.fastq.gz  Sample-8_R2.fastq.gz
Sample-1_R2.fastq.gz  Sample-3_R1.fastq.gz  Sample-4_R2.fastq.gz  Sample-6_R1.fastq.gz  Sample-7_R2.fastq.gz  Sample-9_R1.fastq.gz
Sample-2_R1.fastq.gz  Sample-3_R2.fastq.gz  Sample-5_R1.fastq.gz  Sample-6_R2.fastq.gz  Sample-8_R1.fastq.gz  Sample-9_R2.fastq.gz
```

<br>

The [metadata file for TORMES](https://github.com/nmquijada/tormes#obligatory-options) requires at least 3 tab-separated fields (4th and so on are optional):
 - First column must me called `Samples` and harbor samples names (avoid naming your samples with special characters (such $, \*, /, \, |, ^,...) and spaces or names composed only by numbers). If you need further information about special characters in Linux, please visit this [webpage](https://www.oreilly.com/library/view/learning-the-bash/1565923472/ch01s09.html)
 - Second column must be called `Read1` and harbor the path to the R1 (forward) reads (either fastq or fastq.gz).
 - Third column must be called `Read2` and harbor the path to the R2 (reverse) reads (either fastq or fastq.gz).
 - Fourth (and so on) columns are descriptive. The information included here is not needed for TORMES to work but will be included in the interactive report. You can add as many description columns as needed (including information such as isolation date or source, different codification of each sample, *etc*.). Spaces can be added here.

<br>

If you run ```tormes example-metadata```, a "samples_metadata.txt" file will be created in your output directory and will look like this:
```
Samples Read1   Read2   Description     Use_as_many_descrpition_colums_as_wanted
Sample1 Directory1/S1_R1.fastq.gz       Directory1/S1_R2.fastq.gz       E.coli isolated in 2018 Colistin resistant
Sample2 Directory1/S2_R1.fastq.gz       Directory1/S2_R2.fastq.gz       E.coli isolated in 2017 Aminoglycoside resistant
Sample3 GENOME  Directory2/genome3.fasta        E.coli isolated in 2019 Colistin resistant
```
<br>

Good! This file could be manually edited to create your metadata file. However, as a shortcut we'll use this file just as a template for our metadata file, that I will call ```my-metadata.txt```. Let's just take the header from the four first columns (containing ```Samples```, ```Read1```, ```Read2```and ```Description```fields) of the "samples_metadata.txt" file:

```
head -n 1 samples_metadata.txt | cut -f 1-4 > my-metadata.txt
rm samples_metadata.txt
```
<br>

For this example, you might see that the reads are named like "Sample-1_R1.fastq.gz". We can use that common "Sample-*" part of each read name as the sample name for our samples in ```my-metadata.txt``` file:
```
ls raw-reads/*R1* | sed "s/.*\///" | sed "s/_R1.fastq.gz//" > uno.tmp
```

*\* The temporary file *```uno.tmp ```* contains the names to be used.*

<br>

The next step is to get the path of the forward and reverse reads. Let's use absolute paths to avoid issues regarding relative ones:
```
for i in $(<uno.tmp); do
  realpath raw-reads/${i}_R1.fastq.gz >> dos.tmp
  realpath raw-reads/${i}_R2.fastq.gz >> tres.tmp
done
```
*\* The temporary file *```dos.tmp ```* contains the absolute paths of the R1 reads.*
*\* The temporary file *```tres.tmp ```* contains the absolute paths of the R2 reads.*

<br>

Now we need can add a sort of description, that can be manually edited later on:
```
for i in $(<uno.tmp); do
  echo "This is ${i}" >> cuatro.tmp
done
```
*\* The temporary file *```cuatro.tmp ```* contains a "description" for each sample. This is just an example on how to generate it. This field is not required for TORMES to run*

<br>

Now we can paste these 4 temporary files together in a tab separated format and add the header of to add it to the header we generated before:
```
paste uno.tmp dos.tmp tres.tmp cuatro.tmp | cat >> my-metadata.txt
rm *tmp
```
<br>

The freshly generated ```my-metadata.txt``` will look like: 
```
Samples Read1   Read2   Description
Sample-1        /home/narciso/raw-reads/Sample-1_R1.fastq.gz    /home/narciso/raw-reads/Sample-1_R2.fastq.gz    This is Sample-1
Sample-2        /home/narciso/raw-reads/Sample-2_R1.fastq.gz    /home/narciso/raw-reads/Sample-2_R2.fastq.gz    This is Sample-2
Sample-3        /home/narciso/raw-reads/Sample-3_R1.fastq.gz    /home/narciso/raw-reads/Sample-3_R2.fastq.gz    This is Sample-3
Sample-4        /home/narciso/raw-reads/Sample-4_R1.fastq.gz    /home/narciso/raw-reads/Sample-4_R2.fastq.gz    This is Sample-4
Sample-5        /home/narciso/raw-reads/Sample-5_R1.fastq.gz    /home/narciso/raw-reads/Sample-5_R2.fastq.gz    This is Sample-5
Sample-6        /home/narciso/raw-reads/Sample-6_R1.fastq.gz    /home/narciso/raw-reads/Sample-6_R2.fastq.gz    This is Sample-6
Sample-7        /home/narciso/raw-reads/Sample-7_R1.fastq.gz    /home/narciso/raw-reads/Sample-7_R2.fastq.gz    This is Sample-7
Sample-8        /home/narciso/raw-reads/Sample-8_R1.fastq.gz    /home/narciso/raw-reads/Sample-8_R2.fastq.gz    This is Sample-8
Sample-9        /home/narciso/raw-reads/Sample-9_R1.fastq.gz    /home/narciso/raw-reads/Sample-9_R2.fastq.gz    This is Sample-9
```
<br>

**The metadata file ```my-metadata.txt``` is read to be used for a TORMES run!**

<br>

So... for an all in one shortcut generation of a TORMES metadata file just run:
```
tormes example-metadata
head -n 1 samples_metadata.txt | cut -f 1-4 > my-metadata.txt
ls raw-reads/*R1* | sed "s/.*\///" | sed "s/_R1.fastq.gz//" > uno.tmp
for i in $(<uno.tmp); do realpath raw-reads/${i}_R1.fastq.gz >> dos.tmp; realpath raw-reads/${i}_R2.fastq.gz >> tres.tmp; done
for i in $(<uno.tmp); do echo "This is ${i}" >> cuatro.tmp; done
paste uno.tmp dos.tmp tres.tmp cuatro.tmp | cat >> my-metadata.txt
rm *tmp samples_metadata.txt
```
