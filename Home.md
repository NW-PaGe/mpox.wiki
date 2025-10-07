## Washington MPXV Build

This Nextstrain build follows the structure detailed in the [Pathogen Repo Guide](https://github.com/nextstrain/pathogen-repo-guide).

This description highlights those files and their role in the Washington MPXV build.

---
### Directory structure
```
├── README.md
├── Snakefile
├── .snakemake
├── auspice
├── bin
├── build-configs
├── data
├── defaults
├── example_data
├── logs
├── profiles
├── results
├── rules
└── scripts
├── wa_mpxv
```
---
### Folder descriptions
- `Snakefile`: A Snakefile is a key component of the Snakemake workflow management system, serving as the blueprint for defining and organizing data processing workflows. It is a plain text file that contains a series of rules, each specifying how to transform input files into output files.  
- `.snakemake/`: This folder is created by the Snakemake workflow management system and contains important components that assist in the execution and management of data workflows. The contents help manage the workflow's execution efficiently, ensuring reproducibility and tracking changes throughout the data processing pipeline. 
- `bin/`: Inert files that outline Slack tokens that alert users on Slack of when the build is starting, if an error occurs, where it is being deployed and if it was successful. 
- `build-configs/`: Inert files and folders that have been included for automating Nextstrain builds.
- `data/`: Contains ingested compressed metadata and sequences folders that are then decompressed into their respected .tsv and .fasta files.
- `defaults`: Folder contains default parameters. [Link to in-depth overview of the `defaults` folder](https://github.com/NW-PaGe/mpox/wiki/defaults)