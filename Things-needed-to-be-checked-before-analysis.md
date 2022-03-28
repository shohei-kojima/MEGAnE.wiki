### Quality of input WGS
If the quality of WGS is an important factor for accurate MEV calling. The quality of WGS is often reflected as the number of chimeric reads and unmapped reads. In the case of human WGS, the number of unmapped reads are usually 1% or 2% of total reads. If a given WGS contains substantially a larger fraction of unmapped reads, for example 5%, we do not recommend to analyze such sample.  

### Use of unmapped reads
By default, MEGAnE uses unmapped reads to leverage MEV discovery. However, occasionally, the unmapped read processing takes a long time. In such case, we recommend to use the `-skip_unmapped` option. Below are the typical cases.  

- If the input BAM/CRAM is mapped by DRAGEN, we recommend to use the `-skip_unmapped` option. We noticed that DRAGEN BAM contains a larger number of unmapped reads than BWA, causing it to take a long time to process them.
- Non-human WGS often contains a far larger number of unmapped reads than human. In such cases, we recommend to use the `-skip_unmapped` option. We tested it with several dog WGS and found there is only negligible difference between with and without unmapped read processing.  

### WGS depth
Depth of WGS is critical factor for accurate MEV calling. MEGAnE is optimized for ~30x WGS by default. If you use WGS with less than 20x depth, please use the options below.  
- `-lowdep`: add when the input WGS is 10x to 20x depth.
- `-verylowdep`: add when the input WGS is 5x to 10x depth, though we do not recommend to analyze WGS with less than 10x depth.

### Read length
Read length of WGS is also critical for accurate MEV calling. MEGAnE is optimized for 150bp paired-end WGS by default. We do not recommend to analyze WGS with less than 100bp reads.  

### Joint calling of WGS sequenced by different platforms/options
The discovery of MEVs depends on sequencing platform (e.g. read depth, read length, mapping software, etc). We do NOT recommend to make a joint callset from samples sequenced by different platforms, since some MEVs may be genetyped incorrectly across samples. If you make such joint callset, we strongly recommend to do intense QC after joint calling.
