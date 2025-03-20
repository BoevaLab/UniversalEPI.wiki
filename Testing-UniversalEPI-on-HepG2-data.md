Pre-generated results for the HepG2 cell line can be downloaded from here. These results are generated using the steps described in the section ["Generating prediction on new data"](https://github.com/BoevaLab/UniversalEPI/wiki/Generating-predictions-on-new-data).

## Performance evaluation
One can use the obtained results to calculate the overall correlation as well as distance-stratified correlation using [`Stage2/plot_scores.ipynb`](https://github.com/BoevaLab/UniversalEPI/blob/main/Stage2/plot_scores.ipynb).
![image](https://github.com/user-attachments/assets/fc766144-f333-4c78-8a9c-4625c9ad1de0)
![image](https://github.com/user-attachments/assets/ccd18068-1ecb-4593-aa03-db98fb5eacbe)

## Uncertainty calibration
Using ensembles and estimated aleatoric uncertainty, one can calculate total uncertainty as done in [`Stage2/plot_scores.ipynb`](https://github.com/BoevaLab/UniversalEPI/blob/main/Stage2/plot_scores.ipynb).
![image](https://github.com/user-attachments/assets/db15796c-1715-4069-b464-89ab778ba181)

## Visualizing predictions
Finally, one can visualize the Hi-C predictions using the `plot_arcs()` function defined in [`Stage2/plot_scores.ipynb`](https://github.com/BoevaLab/UniversalEPI/blob/main/Stage2/plot_scores.ipynb).
![image](https://github.com/user-attachments/assets/1af02599-5499-4281-86be-83fc12196430)
