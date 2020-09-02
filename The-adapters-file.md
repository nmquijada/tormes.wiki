TORMES removes the sequencing adapters that might be remaining in your sequencing dataset by using [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic) in a step prior to begin their quality filtering.  

For doing so, an "adapters fasta file" is required.  

When installing TORMES, an **adapters.fasta** file will be created by default in "PATH/TO/TORMES/files/adapters.fasta" and that you can inspect [here](https://github.com/nmquijada/tormes/blob/master/files/adapters.fasta). If any other options are specified, TORMES will look for this file in order to remove the adapters from your dataset.  
This **adapters.fasta** contains the most common adapters used for Illumina library preparation according to the files provided by the Trimommatic developers and that you cand find [here](https://github.com/timflutre/trimmomatic/tree/master/adapters).  

This file can (and must) be modified in case you are using any adapters that differ from the provided ones. If this is your case, you can do two things:

1) Create a new fasta file with your set of primers. You can use the ```-a/--adapter``` option of TORMES in order to make it use this new adapters fasta file (by doing: ```tormes <all options you want> -a PATH/TO/YOUR/new-adapters.fasta```).  
2) Add the new adapters to the default adapters.fasta file provided by TORMES. By doing so, you don't have to specify a new PATH with the ```-a/--adapter``` option. Trimmomatic will look for all the adapters contained in this adapters file.  

<br>

The new adpater sequences must have the regular fasta format. For instance:  
```
>My-new-adapter-1
ACTGACTGACTGACTGACTGACTG
>My-new-adapter-2
ACTGACTGACTGACTGACTGACTG
...
```