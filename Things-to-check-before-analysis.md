### Quality of input WGS
If the quality of WGS is an important factor for accurate MEV calling. The quality of WGS is often reflected as the number of chimeric reads and unmapped reads. In the case of human WGS, the number of unmapped reads are usually 1% or 2% of total reads. If a given WGS contains a substantially larger fraction of unmapped reads, for example 5%, we would not recommend using that dataset for analysis.

### Use of unmapped reads
By default, MEGAnE uses unmapped reads to leverage MEV discovery. However, occasionally, unmapped read processing takes a prohibitively long time. In this case, we recommend trying again with the `-skip_unmapped` option. Below are the typical cases.  

- If the input BAM/CRAM is mapped by DRAGEN, we recommend to use the `-skip_unmapped` option. We noticed that DRAGEN-mapped BAMs contain a larger number of unmapped reads than BWA, causing it to take a long time to process them.
- Non-human WGS often contains a far larger number of unmapped reads than human. In such cases, we recommend to use the `-skip_unmapped` option. We tested it with several dog WGS and found there is a small difference in the number of MEVs detected when comparing with and without unmapped read processing.

### WGS depth
Depth of WGS is a critical factor for accurate MEV calling. MEGAnE is optimized for ~30x WGS by default. If you use WGS with less than 20x depth, please use the options below.  
- `-lowdep`: add when the input WGS is 10x to 20x depth.
- `-verylowdep`: add when the input WGS is 5x to 10x depth, though we do not recommend analyzing WGS with less than 10x depth.

### Read length
Read length of WGS is also critical for accurate MEV calling. MEGAnE is optimized for 150bp paired-end WGS by default. We do not recommend analyzing WGS with less than 100bp reads.  

### Joint calling of WGS sequenced by different platforms/options
The discovery of MEVs depends on sequencing platform (e.g. read depth, read length, mapping software, etc). We do NOT recommend making a joint callset that includes WGS datasets sequenced by different platforms, since some MEVs may be genotyped incorrectly across samples. If you choose to make such joint callset, we strongly recommend intense QC after joint calling.  
For example, MEVs that can be detected by 150-bp WGS or 30x WGS, may not be detected by different settings, such as 100-bp WGS and 15x WGS. Not surprisingly, when merging such datasets with different sequencing settings, we observed that some MEVs were commonly found in one dataset while the same MEVs were not found in the other dataset.  
Those dataset-specific MEVs would not be problematic when you only count the number of MEVs in the cohort or see the positions of insertions, however, it would be problematic when you use these genotypes, e.g. calculation of LD. To remove such MEVs with presumably bad genotypes, we recommend to remove variants that common but specific to some dataset by checking HWE, for example.

