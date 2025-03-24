In this section, we will use two conditions from the [macrophage activation dataset](https://pmc.ncbi.nlm.nih.gov/articles/PMC9707392/): (1) resting macrophage and (2) proinflammatory macrophages activated using a treatment of LPS+IFN<sub>γ</sub> after 24 hours.  

The predicted interactions for each condition can be downloaded from [Zenodo](https://zenodo.org/records/15079440) as described in [`Stage2/differential_interactions.ipynb`](https://github.com/BoevaLab/UniversalEPI/blob/main/Stage2/differential_interactions.ipynb). These predictions are made using the steps described in the section ["Generating prediction on new data"](https://github.com/BoevaLab/UniversalEPI/wiki/Generating-predictions-on-new-data).

## Visualizing differential interactions
The differential interactions are calculated using the maximum confidence fold change and can be visualized for the region of interest using functions `get_max_conf_fc()` and `plot_arcs_differential()` respectively. These are defined in [`Stage2/differential_interactions.ipynb`](https://github.com/BoevaLab/UniversalEPI/blob/main/Stage2/differential_interactions.ipynb).

![image](https://github.com/user-attachments/assets/7af70927-961d-4b84-acb1-9ffb16c150d2)


