# Run the workflow on the cluster (UFL users)

## Step C1: log on the cluster [UFL users]

1) To work on the HiPerGator server, user must first open a terminal. 

User must access the server by entering the following command:

```
ssh (GatorLink ID)@hpg.rc.ufl.edu
```

User will be required to enter their GatorLink account password, then asked to be verified by dual push.
      
2) User will require access to files on the server. To access these files via command line, use the following: 

```
cd /blue/(your group)/(GatorLink ID)
```

You can access to the files of this folder on your computer by adding a server. The address for Windows is as follow: `\\exasmb.rc.ufl.edu`, for Unix (Linux or MacOS) the address: `smb://exasmb.rc.ufl.edu`.
More info [here](https://help.rc.ufl.edu/doc/Samba_Access).

## Step C2: load conda

Before starting the installation of the program, you will need to load `conda`; this required software is listed as follows:

```
module load conda
```

:warning: **This step will be necessary each time you want to use sORTholog on HiPergator.**

After that the step are the same as in [Step 1: install Snakemake and Snakedeploy](#step-1-install-snakemake-and-snakedeploy), [Step 2: deploy workflow](#step-2-deploy-workflow), and [Step 3: configure workflow](#step-3-configure-workflow).

[▲ Back to table of content ▲](#table-of-content)

## Step C3: configure sbatch jobs (Need to be changed if you are not from VDCLab)

Before running the workflow, another config file need to be assessed to configure the sbatch jobs on HiPerGator. This file is `config/slurm/cluster-config.yaml`

Here are the options:

- account: account linked to your HiPerGator. (insert your account here)
- qos: qos account name for HiPerGator. (insert your account here)
- time: time per rule in minutes.
- nodes: number of nodes to use per rules.
- ntasks: number of simultaneous tasks.
- cpus-per-task: number of CPU per tasks on HiPerGator.
- mem: memory allocated per rule if not indicated elsewhere.
- output: destination of the output log.
- error: destination of the error log.
- job-name: name of the job on HiPerGator.

Only the account and qos parameters need to be changed, the other values can be left as defaults.

[▲ Back to table of content ▲](#table-of-content)

## Step C4: run the workflow

Given that the workflow has been properly deployed and configured, it can be executed as follows.

For running the workflow while deploying any necessary software via conda and running on the cluster, run Snakemake with 

```shell
snakemake -j 5 --use-conda --profile config/slurm
```

As previously, if you want to run the workflow with the additional step to speedup the analysis that contains a big dataset you can either:
- Change in the `config.yaml` the parameter `speedup` and change the value to `True`
- Run the workflow adding `-C speedup=True` to the command line as follow:

```shell
snakemake -j 5 --use-conda --profile config/slurm -C speedup=True 
```

As previously you can also generate a report following [Step 5: Generate report](#step-5-generate-report).

[▲ Back to table of content ▲](#table-of-content)

# Additional information

If you want to run it as a job,

1. Make sure that the pipeline is deploy where you are and that you change the `config/config.yaml` accordingly to your needs
2. Create a file name, for exemple `my_project.sh`, and copy and paste the following, changing your e-mail address and other relevant parameters:

```bash
#!/bin/sh
#SBATCH --mail-user=ufid@ufl.edu              # Where to send mail
#SBATCH --mail-type=END                       # Mail events (NONE, BEGIN, END, FAIL, ALL)
#SBATCH --job-name=sbatch_snakemake           # Name of the job in slurm 
#SBATCH --cpus-per-task=1                     # Use 1 core
#SBATCH --mem=4G                              # Memory allocated to run the workflow
#SBATCH --time=30-0:00:00                      # Time for the workflow to run, format DD-HH:MM:SS
#SBATCH --nodes=1                             # Number of node to start the workflow
#SBATCH --output=logs/sbatch_snakemake-%j.out # Output of the sbatch job
#SBATCH --error=logs/sbatch-snakemake-%j.err  # Error log of the sbatch job, including the snakemake workflow notifications

echo "Date start $(date)"

# activate a specific conda environment, if you so choose
module load conda
conda activate snakemake 

# make things fail on errors
set -o nounset
set -o errexit
set -x

### run your commands here!
snakemake -j 5 --use-conda --profile config/slurm
snakemake --report report.zip --report-stylesheet config/report.css

echo "Date end $(date)"
```

3. run the following command

```bash
sbatch my_project.sh
```