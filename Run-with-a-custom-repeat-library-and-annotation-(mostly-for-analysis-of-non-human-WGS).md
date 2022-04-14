When you run with a custom repeat library and annotation, please use the `call_genotype` command.  
Preparation of the necessary files are written in `Prepare a custom repeat library and annotation` page of this wiki.  

```
# Run with a custom repeat library and annotation
singularity exec MEGAnE.sif call_genotype \
-i /path/to/input_BAM_or_CRAM \
-fa /path/to/ref_genome.fa \
-mk /path/to/ref_genome.fa.mk \
-fadb /path/to/ref_genome_blastdb \
-rep /path/to/Dfam_custom.rep \
-repout /path/to/ref_genome.fa.out \
-repremove /path/to/non_ME_rep.txt \
-pA_ME /path/to/ME_with_pA.txt \
-mainchr /path/to/main_chrs.txt \
-sample_name any_name \
-p 4
```
  
If the sex chromosomes of your sample are NOT the same as human (X, chrX, Y, chrY), please specify them with the `-female_sex_chr` and `-male_sex_chr` flag. Please see the `Options for step 1` page as well.  
```
# Run with a custom repeat library and annotation
# specify sex chromosomes as well
singularity exec MEGAnE.sif call_genotype \
-i /path/to/input_BAM_or_CRAM \
-fa /path/to/ref_genome.fa \
-mk /path/to/ref_genome.fa.mk \
-fadb /path/to/ref_genome_blastdb \
-rep /path/to/Dfam_custom.rep \
-repout /path/to/ref_genome.fa.out \
-repremove /path/to/non_ME_rep.txt \
-pA_ME /path/to/ME_with_pA.txt \
-mainchr /path/to/main_chrs.txt \
-sample_name any_name \
-female_sex_chr Z \
-male_sex_chr W \
-p 4
```
  
If your sample does not have sex chromosome (e.g. environmental sex determination), please specify the `-no_sex_chr` option. This option treats all chromosomes as autosomes (only available from v1.0.1.beta).  
```
# Run with a custom repeat library and annotation
# specify sex chromosomes as well
singularity exec MEGAnE.sif call_genotype \
-i /path/to/input_BAM_or_CRAM \
-fa /path/to/ref_genome.fa \
-mk /path/to/ref_genome.fa.mk \
-fadb /path/to/ref_genome_blastdb \
-rep /path/to/Dfam_custom.rep \
-repout /path/to/ref_genome.fa.out \
-repremove /path/to/non_ME_rep.txt \
-pA_ME /path/to/ME_with_pA.txt \
-mainchr /path/to/main_chrs.txt \
-sample_name any_name \
-no_sex_chr \
-p 4
```
