# UniversalEPI

![408486283-61b880b4-8f49-43c4-aeda-03fd2dc3a9a3](https://github.com/user-attachments/assets/8a9bdb2c-5bd8-4b60-9a06-b763696270f5)


UniversalEPI is an attention-based deep ensemble designed to predict enhancer-promoter interactions up to 2 Mb, which can generalize across unseen cell types using only DNA sequence and chromatin accessibility (ATAC-seq) data as input. Additionally, it uses uncertainty estimates to select reliable differential interactions between conditions.

**Input to the model:** ATAC-seq (`.bam`/`.bigwig`+`.bed`) & DNA sequence (`.fa`)

**Output of the model:** Pairwise Hi-C interactions between accessible regions (`.npz`)

Use the links below to get started:
* [Requirements](https://github.com/BoevaLab/UniversalEPI/wiki/Requirements) 
* [Generating predictions for your data](https://github.com/BoevaLab/UniversalEPI/wiki/Generating-predictions-on-new-data)
* [Citing UniversalEPI](https://github.com/BoevaLab/UniversalEPI/wiki/Citation)
* [Codebase](https://github.com/BoevaLab/UniversalEPI)


