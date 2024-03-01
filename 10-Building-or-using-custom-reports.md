# How to Add Custom Analysis to the BGCFlow Report
As mentioned in the previous [chapter](https://github.com/NBChub/bgcflow/wiki/03-Building-and-Serving-Reports), one of the core features of BGCFlow is its support for custom reports, a powerful aspect that allows users to tailor their analyses to meet specific research needs. Custom reports let you focus on the BGC aspects most relevant to your work. Whether you're interested in specific types of natural products, comparing BGCs across species, or uncovering new BGCs, custom reports provide the tools you need to dig deeper into your data. And what's more important, is that you can share it the resulting report with your colleagues or community and make it reproducible.



# Example Project ‐ Saccharopolyspora Dataset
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