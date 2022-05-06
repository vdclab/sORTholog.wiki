Welcome to the sORTholog wiki!

Here you will find all you need to know to setup, install and run sORTholog. This page will give you basic instructions to rapidly get sORTholog installed and working. If you want more detailed instructions on how sORTholog works or what all sORTholog options mean then be sure to check out the other pages in the sORTholog wiki (see sidebar).

![sORTholog Overview](https://raw.githubusercontent.com/vdclab/sORTholog/master/doc/sORTholog_overview.png)

# Overview

# Quickstart

These are the commands needed to quickly install setup and get started running sORTholog.

## Snakemake and Snakedeploy installation

Snakemake and Snakedeploy are best installed via the [Mamba package manager](https://github.com/mamba-org/mamba) (a drop-in replacement for conda). If you have neither Conda nor Mamba, it can be installed via [Mambaforge](https://github.com/conda-forge/miniforge#mambaforge). For other options see [here](https://github.com/mamba-org/mamba).

To install Mamba by conda, run

```shell
conda install mamba -n base -c conda-forge
```

Given that Mamba is installed, run 

```shell
mamba create -c bioconda -c conda-forge --name snakemake snakemake snakedeploy
```

to install both Snakemake and Snakedeploy in an isolated environment. 

## sORTholog deployement

Given that Snakemake and Snakedeploy are installed and available (see [Step 1: install Snakemake and Snakedeploy](#snakemake-and-snakedeploy-installation)), the workflow can be deployed as follows.

Activate the snakemkae environment

```shell
conda activate snakemake
```

then deploy sORTholog

```shell
snakedeploy deploy-workflow https://github.com/vdclab/sORTholog path/to/sORTholog --tag 0.4.9
```

