### -i [path to cohort_name_MEI_jointcall.vcf.gz]
Please specify the joint call VCF of MEI generated in step 2. The file name should be 'cohort_name_MEI_jointcall.vcf.gz'. This is always required.  

### -a [path to cohort_name_MEA_jointcall.vcf.gz]
Please specify the joint call VCF of absent MEs generated in step 2. The file name should be 'cohort_name_MEA_jointcall.vcf.gz'. This is always required.  

### -outdir [dir_name; default = vcf_for_impute_out]
Please specify a directory where intermediate files and results will be output. By default, MEGAnE generates a directory 'jointcall_out'.  

### -do_not_overwrite
Please specify when you do NOT want to overwrite existing results. By default, MEGAnE does NOT stop when there are existing result files.  

### -cohort_name [cohort_name; default = YYYY-MM-DD-HHMMSS]
Please specify a cohort name which will be used as output file names. By default, the date and the analysis time will be used.  
