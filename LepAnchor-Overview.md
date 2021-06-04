Snakemake lets you output directed acyclic graphs of the workflow, so here is the simplified one. It's immediately obvious that Lep-Anchor has **a lot** more moving parts than Lep-Map3. For all the dirty details, have a look at [the detailed workflow](https://github.com/pdimens/LepMak3r/wiki/LepAnchor-Details). You can generate one yourself with the command
```bash
snakemake --snakefile rules/LepAnchor.smk --directory . --rulegraph | dot -Tpng > rulegraph.png
```

![pipeline overview](https://github.com/pdimens/LepMak3r/blob/main/.misc/LepAnchor.rulegraph.png)



