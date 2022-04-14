# Step 0
- Step 0 is the same as human WGS.  
- In the example below, `./megane_kmer_set/reference_non_human_genome.fa.mk` will be generated. In the case of human genoem (~3 billion bases), this step takes ~10 min and requires ~50GB RAM.  
```
sif=/path/to/MEGAnE.sif

singularity exec ${sif} build_kmerset \
-fa /path/to/reference_non_human_genome.fa \
-outdir megane_kmer_set
```
  
# Step 1
- When you run with a custom repeat library and annotation, please use the `call_genotype` command.  
- Preparation of the necessary files are written in `Prepare a custom repeat library and annotation` page of this wiki.  
- **Analysis for non-human may require further options (e.g. `-skip_unmapped` option). Please also read ["Things needed to be checked before analysis"](https://github.com/shohei-kojima/MEGAnE/wiki/Things-needed-to-be-checked-before-analysis) page for details.**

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
  
- If the sex chromosomes of your sample are NOT the same as human (X, chrX, Y, chrY), please specify them with the `-female_sex_chr` and `-male_sex_chr` flag. Please see the `Options for step 1` page as well.  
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
  
- If your sample does not have sex chromosome (e.g. environmental sex determination), please specify the `-no_sex_chr` option. This option treats all chromosomes as autosomes (only available from v1.0.1.beta).  
```
# Run with a custom repeat library and annotation
# The sample does not have sex chromosome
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

# Step 2
- In this step, users need to specify the repeat library with the `-rep` flag. The repeat library to be specified here must be the same as one specified in the step 1.  
- The discovery of MEVs depends on sequencing platform (e.g. read depth, read length, mapping software, etc). We do NOT recommend making a joint callset that includes WGS datasets sequenced by different platforms, since some MEVs may be genotyped incorrectly across samples. If you choose to make such joint callset, we strongly recommend intense QC after joint calling.  
- If the sex chromosomes of your sample are NOT the same as human (X, chrX, Y, chrY), please specify them with the `-female_sex_chr` and `-male_sex_chr` flag. Please see the Options for step 2 page as well.  
- If your samples do not have sex chromosome, please specify the `-no_sex_chr` option (available from v1.0.1.beta).  
```
sif=/path/to/MEGAnE.sif

# first, list up samples (output directories from Step 1) you are going to merge
ls -d /path/to/[all_output_directories] > dirlist.txt

# merge non-reference ME insertions
singularity exec ${sif} joint_calling_hs \
-merge_mei \
-f dirlist.txt \
-fa /path/to/reference_human_genome.fa \
-rep /path/to/Dfam_custom.rep \
-cohort_name test

# merge reference ME polymorphisms
singularity exec ${sif} joint_calling_hs \
-merge_absent_me \
-f dirlist.txt \
-fa /path/to/reference_human_genome.fa \
-rep /path/to/Dfam_custom.rep \
-cohort_name test
```