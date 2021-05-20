Snakemake lets you output directed acyclic graphs of the workflow, so here is the simplified one. For all the dirty details, have a look at [the detailed workflow](https://github.com/pdimens/LepMak3r/wiki/Workflow-(detailed)). For now, enjoy the simplicity of this pipeline:

![pipeline overview](https://github.com/pdimens/LepMak3r/blob/main/.misc/LepMap.rulegraph.png)


Footnote:
You can generate one yourself with the command
```bash
snakemake --snakefile rules/LepMap3.smk --directory . --rulegraph | dot -Tpng > rulegraph.png
```