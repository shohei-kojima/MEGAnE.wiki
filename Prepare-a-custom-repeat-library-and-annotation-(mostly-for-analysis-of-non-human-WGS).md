### About this page

MEGAnE can take a custom repeat library and repeat annotations. Such files are required when non-human WGS will be analyzed or human WGS will be analyzed by custom settings.  
**Important**: the preparations below are NOT required when you use the `call_genotype_37` or `call_genotype_38` command.  

### Files to be prepared
- Repeat library
- Repeat annotation (RepeatMasker output)
- A list of non-ME repeats
- A list of MEs with poly-A tail
- List of main chromosomes
- BLAST database of the reference genome

### Preparation of repeat library
If you have a repeat library file from RepBase, you can directly use the file for MEGAnE. If not, you can prepeare from Dfam repeat database. Here, we will explain how to prepare a repeat library from Dfam.  
This step requires an external script `famdb.py` which is available from [here](https://github.com/Dfam-consortium/FamDB).

```
# download Dfam repeat library
wget https://www.dfam.org/releases/Dfam_3.2/families/Dfam_curatedonly.h5.gz
gzip -d Dfam_curatedonly.h5.gz

# export repeat consensus sequences as embl format
# please replace "[taxomony_id]" to your interest
python famdb.py -i ./Dfam_curatedonly.h5 families -f embl -ad [taxomony_id] > Dfam_custom.embl

# convert to a style that MEGAnE can use
singularity exec MEGAnE.sif python /usr/local/bin/MEGAnE/helper_scripts/Dfam_embl_to_MEGAnE_rep.py -i Dfam_custom.embl
```
The commands above should generate a `Dfam_custom.rep` file. This file will be used as a repeat library for MEGAnE (will be specified with the `-rep` flag).  


### Preparation of repeat annotation (RepeatMasker output)
This step requires RepeatMasker. To install, please see the [official instruction](http://www.repeatmasker.org/RepeatMasker/).
**Important**: The repeat annotation must be prepared with the same Dfam repeat database as used in above (`Preparation of repeat library` section). To this end, the Dfam database that come along with RepeatMasker must be replaced with the one downloaded above (i.e. Dfam_curatedonly.h5.gz of Dfam3.2) before configulation of RepeatMasker.
```
# replace the default Dfam lib to custom Dfam lib
cp /path/to/Dfam_curatedonly.h5 /path/to/RepeatMasker/Libraries/Dfam.h5

# configure RepeatMasker
cd  /path/to/RepeatMasker
perl ./configure

# run RepeatMasker to make repeat annotations
# please replace "[taxomony_id]" to your interest (i.e. the same taxid that you used above (see `export repeat consensus sequences as embl format` section))
# this will take several hours to days
RepeatMasker \
/path/to/ref_genome.fa \
-species [taxomony_id] \
-s -no_is -a -pa 12
```
The command above will generate `ref_genome.fa.out` file along with some other files. MEGAnE will take the `.fa.out` file with the `-repout` flag.  

### Preparation of a list of non-ME repeats
In this step, users need to manually list up non-ME repeats in the repeat library prepared above. In most cases, there are no or only a few non-ME repeats, such as satellite and Unknown.  
```
# list up repeat families in your custom repeat library
cat Dfam_custom.rep | grep '>' | cut -f 2 | sort | uniq
```
The command above will output something like below (below is the example of human repeats).
```
DNA
DNA/Crypton
DNA/Crypton-A
DNA/hAT
...
SINE/tRNA-Deu
SINE/tRNA-Deu-L2
SINE/tRNA-RTE
```
If you find any non-ME repeats in the list, please list up in a file. If there is no repeat to be removed from analysis, please make an empty file. The file will be specified with the `-repremove` flag.  
```
cat << _EOT_ > non_ME_rep.txt
Satellite
Satellite/acromeric
Satellite/centromeric
Satellite/subtelomeric
Unknown
_EOT_
```

### Preparation of a list of MEs with polyA tail
MEGAnE uses polyA reads to leverage discovery of MEVs. To this end, we are going to specify families of MEs with polyA tail.  
```
# list up repeat families in your custom repeat library
cat Dfam_custom.rep | grep '>' | cut -f 2 | sort | uniq
```
The command above will output something like below (below is the example of human repeats).
```
DNA
DNA/Crypton
DNA/Crypton-A
DNA/hAT
...
SINE/tRNA-Deu
SINE/tRNA-Deu-L2
SINE/tRNA-RTE
```
If you find any MEs that carry polyA tail in the list, please list up in a file. If there is no repeat to be removed from analysis, please make an empty file. The file will be specified with the `-pA_ME` flag.  
```
cat << _EOT_ > ME_with_pA.txt
SINE/Alu
LINE/L1
Retroposon/SVA
_EOT_
```

### Preparation of a list of main chromosomes
Some genome builds contain unplaced and alternative contigs. To exclude such contigs from analysis, please list up chromosome names (often the chromosome names of the primary assembly) in a file. The file will be specified with the `-mainchr` flag.  
NB: Please specify all autosomes even if you intend to analyze only specific chromosome(s). MEGAnE will analyze chromosomes specified in a file with the '-mainchr' flag. In other words, if you delete specific chromosome(s) from this file, MEGAnE does not analyze those chromosome(s). However, this is not recommended. MEGAnE will estimate an appropriate threshold to remove likely false positives by sampling a substantial number of MEV candidates and calculating the number of breakpoint-supporting reads. If you specify a limited number of autosomes, there may be insufficient data to estimate a proper threshold. When you specify specific chromosome(s) in a file with the '-mainchr' flag, please use this option at your own risk.  
```
# in the case of human (GRCh38)
cat << _EOT_ > main_chrs.txt
chr1
chr2
chr3
...
chr22
chrX
chrY
_EOT_

# in the case of human (GRCh37)
cat << _EOT_ > main_chrs.txt
1
2
3
...
22
X
Y
_EOT_
```

### Preparation of BLAST database of the reference genome
MEGAnE takes blastdb of a reference genome with the `-fadb` flag. The blastdb can be made using makeblastdb command.  
```
# generate blastdb
singularity exec MEGAnE.sif /usr/local/bin/ncbi-blast-2.12.0+/bin/makeblastdb \
-in /path/to/ref_genome.fa \
-out /path/to/ref_genome_blastdb \
-dbtype nucl \
-parse_seqids
```
