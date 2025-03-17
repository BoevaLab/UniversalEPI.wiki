## Step 1: ATAC-seq Preprocessing
We need to do cross-cell-type normalization using the GM12878 cell line as the reference.
1. Ensure that GM12878 ATAC-seq bigwig is present in `data/atac/raw`.
2. Enter the directory with preprocessing scripts
```
cd preprocessing/atac
```
3. Run the normalization script 
   - If you have bam files as input
   ```
   python normalize_atac.py -p ../../data/atac/raw/ --input_bam ../../data/atac/raw/<cell_line1>.bam ../../data/atac/raw/<cell_line2>.bam 
   ```
   - If you have bigwig and peak files as input
   ```
   python normalize_atac.py -p ../../data/atac/raw/ --input_bw ../../data/atac/raw/<cell_line1>.bigWig ../../data/atac/raw/<cell_line2>.bigWig --input_bed ../../data/atac/raw/<cell_line1>.bed ../../data/atac/raw/<cell_line2>.bed
   ```
   where <cell_line1> and <cell_line2> are the names of your cell lines/conditions. 

This will create the normalized bigwig files `../data/atac/raw/<cell_line1>_normalized.bw`, `../data/atac/raw/<cell_line2>_normalized.bw` and deduplicated peak files `../data/atac/raw/<cell_line1>_dedup.bed`, `../data/atac/raw/<cell_line2>_dedup.bed`.

While the above example shows how to run the script when you have two cell lines, the script can be run for any number of cell lines.