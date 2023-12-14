An example use case of BGCFlow can be seen in the manuscript [Nuhamunada, M., O.S. Mohite et al. (2023)](https://doi.org/10.1101/2023.06.14.545018). This section will explain how to set up the configurations required to generate the dataset which are being used in the analysis of Saccharopolyspora genomes.

## 1. Download the dataset
- Donwload the dataset containing the BGCFlow runs from [Zenodo](https://doi.org/10.5281/zenodo.8018055)

```bash
# move to bgcflow dir
cd bgcflow

# download and extract dataset
wget https://zenodo.org/record/8018055/files/saccharopolyspora_dataset.zip
unzip saccharopolyspora_dataset.zip
```

## 2. Re-run the dataset using the latest BGCFlow version
Make necessary changes to the config file, and run bgcflow:
```bash
bgcflow run
```

Instruction to generate the figures from the manuscript is available at https://github.com/NBChub/saccharopolyspora_manuscript