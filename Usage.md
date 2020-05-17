## If you are familiar with Snakemake
In the working directory:
```bash
snakemake --cores 16
```
where the number after `--cores` is the total number of threads you want Snakemake to scale for.

## If you are unfamiliar with Snakemake
The provided `Snakefile` and rules in `rules/*.smk` have everything required to run the pipeline. On your part, you will need to create a pedigree file and have your filtered VCF ready. To run the software, make sure you are in a `conda` environment with Snakemake installed, and it will be as simple as entering this command in the working directory:
```bash
snakemake --cores 16
```
Of course in this case `16` is just an example and you will need to provide the number of cores you would like it to use. Snakemake will then generate its job graph and perform the tasks as necessary to produce the distance files, all scaled to the number of cores you've allowed it to use. In the event a job gets interrupted, running Snakemake again will pick up at the rule it left off, so there shouldn't be a need to restart things from scratch.

### The "Before" and "After"
So you understand what to expect during a run, here is what the working directory should look like before you start:
```
Folder_name
├── config.yaml
├── filtered_data.vcf
├── pedigree_file.txt
├── Snakefile
├── LM3      # directory of the Lep-Map3 modules
├── rules    # directory of the rule files
├── scripts  # directory of the Bash, R, and extra conversion scripts
```
