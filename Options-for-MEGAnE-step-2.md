### -merge_mei
Please specify the type of polymorphic ME to be merged. Either '-merge_mei' or '-merge_absent_me' is required.  

### -merge_absent_me
Please specify the type of polymorphic ME to be merged. Either '-merge_mei' or '-merge_absent_me' is required.  

### -f [path to a file]
Please specify a file containing paths to the output directories of step 1. This is always required.  

### -fa [path to the reference genome fasta file]
Please specify the reference fasta file which was used for read mapping by BWA MEM. This should be the same as the reference fasta file specified with the '-fa' flag in step1.  

### -rep [path to the RepBase file used in step 1]
This option is NOT required when you run MEGAnE using Singularity command `call_genotype_37` or `call_genotype_38` or `call_genotype_m38`. Otherwise, please specify the repeat sequences provided from RepBase, which was specified with the flag '-rep' in step1 (RepBase file).  

### -chr [chromosome name(s), delimiter must be comma (e.g. chr1,chr2,chr3)]
With this option, MEGAnE only merge variants in the specified chromosomes. This is particularly useful when merging a large number of samples (e.g. > 10,000 individuals). When running step-2, MEGAnE loads all variants in RAM. Joint calling of ~10,000 individuals required 50 GB RAM usage. In such cases, joint calling of each single chromosome with this option greatly reduces the amount of RAM usage, because MEGAnE only loads variants on the specified chromosome(s).  

### -female_sex_chr [default = 'chrX,X']
Please specify name(s) of sex chromosome(s) which are deploid in female. When specifying 2 or more names, please use comma as a delimiter. Chromosomes matching the specified name(s) will be treated as sex chromosome(s) which are diploid in female but haploid in male.  

### -male_sex_chr [default = 'chrY,Y']
Please specify name(s) of sex chromosome(s) which are specific to male. When specifying 2 or more names, please use comma as a delimiter. Chromosomes matching the specified name(s) will be treated as sex chromosome(s) which are absent in female but haploid in male.  

### -no_sex_chr
Please specify if your sample does not contain sex chromosome (e.g. environmental sex determination). If this is specified, all chromosomes will be treated as autosomes.  

### -outdir [dir_name; default = jointcall_out]
Please specify a directory where intermediate files and results will be output. By default, MEGAnE generates a directory 'jointcall_out'.  

### -do_not_overwrite
Please specify when you do NOT want to overwrite existing results. By default, MEGAnE does NOT stop when there are existing result files in the specified directory.  

### -cohort_name [cohort_name; default = YYYY-MM-DD-HHMMSS]
Please specify a cohort name which will be used as output file names. By default, the date and the analysis time will be used.  
