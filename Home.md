**Welcome to the BGCFlow wiki!**

This WIKI will guide you through BGCFlow, a systematic workflow for the analysis of biosynthetic gene clusters across large collections of genomes (pangenomes) from internal & public datasets.

Table of Contents
-----------------
* [Quick Start](#Quick-Start)
* [Workflow Overview](#Workflow-Overview)
* [Main Workflow Usage](#Main-Workflow-Usage)
* [Sub workflows](https://github.com/NBChub/bgcflow/wiki/Sub-workflows)
  * [Running a comparative BGC workflows](https://github.com/NBChub/bgcflow/wiki/Sub-workflows#running-a-comparative-bgc-workflows)
* [Advanced Configurations](#Advanced-configurations)
  * [Configuring Rule Parameters](https://github.com/NBChub/bgcflow/wiki/Advanced-Configurations#configuring-rule-parameters)
    * [Switching between antiSMASH version](https://github.com/NBChub/bgcflow/wiki/Advanced-Configurations#switching-between-antismash-version)
    * [Using different GTDB releases](https://github.com/NBChub/bgcflow/wiki/Advanced-Configurations#using-different-gtdb-releases)
    * [Using `ani_screen` in GTDB-tk](https://github.com/NBChub/bgcflow/wiki/Advanced-Configurations#using-ani_screenin-gtdb-tk)
* [Development Guide](https://github.com/NBChub/bgcflow/wiki/Development-Guide)
  * [Pre-commits](https://github.com/NBChub/bgcflow/wiki/Development-Guide#pre-commits)
  * [Unit test](https://github.com/NBChub/bgcflow/wiki/Development-Guide#unit-test)

## Quick Start
A quick and easy way to use BGCFlow using [`bgcflow_wrapper`](https://github.com/NBChub/bgcflow_wrapper).

1. Create a conda environment and install the [BGCFlow python wrapper](https://github.com/NBChub/bgcflow_wrapper) :

```bash
# create and activate a new conda environment
conda create -n bgcflow pip -y
conda activate bgcflow

# install BGCFlow wrapper
pip install git+https://github.com/NBChub/bgcflow_wrapper.git
```

2. Deploy and run BGCFlow:
```bash
# Deploy and run BGCFlow
BGCFLOW_PATH="<change this to your desired path for BGCFlow>"
bgcflow clone $BGCFLOW_PATH # clone BGCFlow to BGCFLOW_PATH
cd $BGCFLOW_PATH # move to BGCFLOW_PATH
bgcflow init # initiate BGCFlow config and examples from template
bgcflow run -n # do a dry run, remove the flag "-n" to run the example dataset
```

- For detailed usage and configurations, have a look at the [BGCFlow WIKI](https://github.com/NBChub/bgcflow/wiki/)  :warning:  `under development`
- Read more about [`bgcflow_wrapper`](https://github.com/NBChub/bgcflow_wrapper) for a detailed overview of the command line interface.

[![asciicast](https://asciinema.org/a/595149.svg)](https://asciinema.org/a/595149)

## Workflow overview
The main Snakefile workflow comprises various pipelines for data selection, functional annotation, phylogenetic analysis, genome mining, and comparative genomics for Prokaryotic datasets.

![dag](https://raw.githubusercontent.com/NBChub/bgcflow/main/workflow/report/images/rulegraph_annotated.png)

Available pipelines in the main Snakefile can be checked using the following command:
```
bgcflow pipelines
```