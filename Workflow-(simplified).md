Snakemake lets you output directed acyclic graphs of the workflow, so here is the simplified one. For all the dirty details, have a look at the detailed workflow.
![pipeline overview](https://github.com/pdimens/LepMak3r/blob/master/misc/rulegraph.png)


Footnote:
You can generate one yourself with the command
```bash
snakemake -s Snakefile --rulegraph | dot -Tpng > rulegraph.png
```