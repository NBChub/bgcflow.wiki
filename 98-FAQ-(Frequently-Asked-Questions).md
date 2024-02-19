### Cross pipeline dependency FAQ
<details>
<summary><b>I did not ask BGCFlow to run <code>automlst_wrapper</code>, but it still runs <code>automlst_wrapper</code> when I just run <code>roary</code>?</b></summary>
While running pangenome analysis with Roary does not require the output of automlst, the BGCFlow `roary` pipeline includes additional visualization step which needs the phylogenetic tree build by `automlst_wrapper`. Hence, `automlst_wrapper`is triggered by Snakemake.
</details>

### Advanced configurations FAQ
<details>
<summary><b>Can I use genbank files instead of fasta as input?</b></summary>
Yes, to utilize genbank files as inputs, add the variable `input_type` in the project configuration file.

You can find the project configuration file under the config folder:
```bash
config/
├── Lactobacillus_delbrueckii
│   ├── project_config.yaml # --> open this file (project configuration file) using a text editor
│   └── samples.csv
└── config.yaml
```

Using a text editor, add the `input_type` in the `project_config.yaml`
```bash
name: Lactobacillus_delbrueckii_gbk
pep_version: 2.1.0
description: "Lactobacillus delbrueckii 27 01 2023"
sample_table: samples.csv
input_type: "gbk"

#### RULE CONFIGURATION ####
# rules: set value to TRUE if you want to run the analysis or FALSE if you don't
rules:
  seqfu: TRUE
...
```
</details>

<details>
<summary><b>Can I specify a custom location for my input files?</b></summary>
Yes, there are several ways to speficy a specific input location or directory of the custom input files.

1. add the variable `input_folder` in the project configuration file.

You can find the project configuration file under the config folder:
```bash
config/
├── Lactobacillus_delbrueckii
│   ├── project_config.yaml # --> open this file (project configuration file) using a text editor
│   └── samples.csv
└── config.yaml
```

Using a text editor, add the `input_type` in the `project_config.yaml`
```bash
name: Lactobacillus_delbrueckii_gbk
pep_version: 2.1.0
description: "Lactobacillus delbrueckii 27 01 2023"
sample_table: samples.csv
input_folder: "my_custom_input_folder"

#### RULE CONFIGURATION ####
# rules: set value to TRUE if you want to run the analysis or FALSE if you don't
rules:
  seqfu: TRUE
...
```
</details>

### Troubleshooting FAQ
<details>
<summary><b>I cannot resume BGCFlow runs because the workflow is locked after I manually ends then run. How do I resume the workflow?</b></summary>

If you're having trouble resuming interrupted runs, it's likely due to Snakemake’s directory locking mechanism. This feature is designed to prevent concurrent access that could compromise the data integrity of ongoing analyses. To unlock the workflow and allow it to resume, you can use the <code>--unlock</code> parameter with Snakemake or use the BGCFlow CLI <code>bgcflow run --unlock</code> (available for <code>bgcflow wrapper</code> version <code>v0.2.6</code> and above). We recommend users to always use the latest release (currently <code>v0.3.5</code>), which is available from PyPi [here](https://pypi.org/project/bgcflow_wrapper/).

</details>