# Welcome to the MEGAnE wiki!

### Scheme of analysis by MEGAnE
- In the Step 0, MEGAnE generates k-mer set files which will be used in the downstream analysis. This step will take ~10 min and 50GB memory in the case of GRCh38.
- In the Step 1, MEGAnE will perform individual-level analysis. This step discovers and genotypes ME variants (MEVs, i.e. insertionally polymorphic MEs). Typical 30x human WGS takes 1 to 2 hours and up to 15GB memory using 2 threads.
- In the Step 2, MEGAnE merges multiple samples and makes a joint callset.
- In the Step 3, MEGAnE reshapes the joint callset for downstream analysis.

<img src="https://github.com/shohei-kojima/MEGAnE/blob/master/docs/MEGAnE_analysis_flow.png" width="500">
