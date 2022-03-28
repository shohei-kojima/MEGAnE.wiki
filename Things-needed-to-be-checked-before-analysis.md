### Quality of input WGS
If the quality of WGS is an important factor for accurate MEV calling. The quality of WGS is often reflected as the number of chimeric reads and unmapped reads. In the case of human WGS, the number of unmapped reads are usually 1% or 2% of total reads. If a given WGS contains substantially a larger fraction of unmapped reads, for example 5%, we do not recommend to analyze such sample.  

### WGS depth
Depth of WGS is critical factor for accurate MEV calling. MEGAnE is optimized for ~30x WGS by default. If you use WGS with less than 20x depth, please use the options below.  
- `-lowdep`: add when the input WGS is 10x to 20x depth.
- `-verylowdep`: add when the input WGS is 5x to 10x depth, though we do not recommend to analyze WGS with less than 10x depth.

### Read length
Read length of WGS is also critical for accurate MEV calling. MEGAnE is optimized for 150bp paired-end WGS by default. We do not recommend to analyze WGS with less than 100bp reads.  

### Use of unmapped reads
By default, MEGAnE uses unmapped reads to leverage MEV discovery. It usually does not matter when analyzing human WGS, however, it takes a long time in the case of non-human WGS, due to a far larger number of unmapped reads. In such cases, we recommend to use the `-skip_unmapped` option. We tested it with several dog WGS and found there is only negligible difference between with and without unmapped read processing.  
