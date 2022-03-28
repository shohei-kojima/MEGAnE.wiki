### -fa [path to reference genome]
**Important**: This is always required.  
Please specify the reference fasta file which was used for read mapping. For example, you need to specify GRCh38DH if you mapped WGS reads to GRCh38DH.  

### -prefix [string]
This is optional. Specify prefix of the k-mer file. If this was not specified, prefix will be the file name of the input reference genome. Two files, `[prefix].mk` and `[prefix].mi`, will be generated.  

### -outdir [string; default = megane_kmer_set]
This is optional. Specify output directory. If this was not specified, `./megane_kmer_set` will be generated.  
