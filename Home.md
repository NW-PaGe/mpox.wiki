## Washington Mumps Build

This Nextstrain build follows the structure outlined in the [Pathogen Repo Guide](https://github.com/nextstrain/pathogen-repo-guide?utm_source=chatgpt.com). That resource provides a broader context for adapting pathogen builds; most Washington-specific customizations here are made by editing only a small set of files. This description highlights those files and their role in the Washington mumps build.

The build consists of two primary workflows:

ingest/ – [link to ingest workflow]
Download mumps data (from GenBank/NCBI and other sources), clean and standardize metadata, and curate Washington-specific fields for downstream use.

phylogenetic/ – [link to phylogenetic workflow]
Subsample mumps sequences, apply Washington-specific filters, and generate phylogenetic trees for visualization in Nextstrain Auspice.

Directory structure
.
├── README.md
├── ingest
├── nextclade
├── phylogenetic
├── shared
├── nextstrain-pathogen.yaml



ingest/
Workflow for pulling raw mumps data from NCBI and reformatting metadata. See [ingest](https://github.com/DOH-DAH0303/measles/wiki/Ingest)
 for comparable documentation.

nextclade/
Workflow for producing the Washington-specific Nextclade dataset, ensuring compatibility with the rooted reference genome used in the build.

nextstrain-pathogen.yaml
Enables nextstrain run and nextstrain build from any working directory location.

phylogenetic/
Workflow for filtering, subsampling, and building trees for Washington mumps. See [phylogenetic](https://github.com/NW-PaGe/mumps/wiki/phylogenetic)
 for similar documentation.

shared/
Contains Python scripts and helper functions used across workflows.