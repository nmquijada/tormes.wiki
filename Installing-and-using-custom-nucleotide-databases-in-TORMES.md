TORMES now allows the inclusion of user customized nucleotide databases for genes searching. There is not limit in the number of databases to include! All of them will also appear in the interactive *tormes_report.html* file.

<br>

The software that performs such nucleotide gene searches is [ABRicate](https://github.com/tseemann/abricate), that requires a specific format of the FASTA headers to work:

Imagine you want to create a database for TORMES called "mydatabase" and that the nucleotide sequences that you want to and you have your sequences in a file called “mydatabase-genes.fasta”. Then:  

  - Each fasta header must start with ```>mydatabase```
  - Gene name, gene accession and further descriptions can be included in the fasta headers and will appear in the results. This information must be separated by 3 '~' (~~~). For instance:


```
>mydb~~~gene_ID~~~gene_accession~~~Further descriptions that can include spaces
```

<br>

For instance, this is the header of the *mcr-3.2* gene in the ResFinder database (already formatted for ABRicate and TORMES):  

```
>resfinder~~~mcr-3.2_1~~~NMWW01000143~~~Colistin mcr-3.2
```

<br>

Once your FASTA file has been formatted accordingly, just run:  

```
tormes-install-custom-genes-db.sh -i mydatabase-genes.fasta -d mydatabase
```

Your database will be formatted and installed to be used in TORMES.  
At any time, you can check the installed gene databases by typing:  ```abricate --list```  

<br>

For using your custom gene database in TORMES, just specify them as a string (space-separated list of words) between quotes (either "" or '') after the ```--custom_genes_db``` flag.  

<br>

For instance, imagine you have your metadata file named "metadata.txt", you want an output called "tormes-with-mydbs" and you want to include 3 custom databases in the analysis that you previously formatted (as described before) and named "mydb1", "mydb2" and "mydb3". For running TORMES in such case, you must type the following command:

```
tormes -m metadata.txt -o tormes-with-mydbs --custom_genes_db "mydb1 mydb2 mydb3"
```
