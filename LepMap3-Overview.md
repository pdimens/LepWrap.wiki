Snakemake lets you output directed acyclic graphs of the workflow, so here is the simplified one. For all the dirty details, have a look at [the detailed workflow](https://github.com/pdimens/LepMak3r/wiki/LepMap3-Details). You can generate one yourself with the command
```bash
snakemake --snakefile rules/LepMap3.smk --directory . --rulegraph | dot -Tpng > rulegraph.png
```

![pipeline overview](https://github.com/pdimens/LepMak3r/blob/main/.misc/LepMap.rulegraph.png)