## What to have before
So you understand what to expect during a run, here is what the working directory should look like before you start. Notice that you will need to provide the filtered vcf and pedigree files. You can name them whatever you want, as long as you use their correct names in the `config.yaml`.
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

## What you will have after
When LepWrap finishes, your directory structure will look like this (most files omitted for clarity):
```
Folder_name
├── 1_ParentCall
│   └── data.call.gz
├── 2_Filtering
│   └── data_f.call.gz
├── 3_SeparateChromosomes
├── 4_OrderMarkers
│   ├── best.trim
│   ├── iterations
│   └── logs
│       ├── recombination
│       ├── runs
├── 5_Trim
│   └── logs
├── 6_OrderMarkers
│   ├── iterations
│   └── logs
│       ├── recombination
│       └── runs
├── 7_Distances
├── 7_DistancesSexAverage
│   └── logs
├── 7_Intervals
│   └── logs
├── LM3
├── rules
├── scripts
```