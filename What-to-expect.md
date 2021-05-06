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
When LepWrap finishes, your directory structure will look like this:

(files omitted for clarity, only showing folders):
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
│       └── trimming
├── 5_OrderMarkers
│   ├── iterations
│   └── logs
│       ├── recombination
│       └── runs
├── 6_Distances
├── 6_DistancesSexAverage
│   └── logs
├── 6_Intervals
│   └── logs
├── LM3
├── rules
├── scripts
```

The folder structure for `4_OrderMarkers` and `5_OrderMarkers` are similar, except that `5_OrderMarkers` does not have a trimming step, and therefore doesn't include any trimming folders. For 5_OrderMarkers, the folder will look like this:
```
5_OrderMarkers
├── best.likelihoods
├── best.trim
│   ├── ordered.1.trimmed
│   ├── ordered.2.trimmed
│   ├── ordered.3...
├── iterations
│   ├── ordered.1.1
│   ├── ordered.1.2
│   ├── ordered.1...
├── logs
│   ├── recombination
│   │   ├── ordered.1.1.recombination
│   │   ├── ordered.1.2.recombination
│   │   ├── ordered.1.3...
│   ├── runs
│   │   ├── ordered.1.1.log
│   │   ├── ordered.1.2.log
│   │   ├── ordered.1.3...
│   ├── trimming
│   │   ├── ordered.1.1.removed
│   │   ├── ordered.1.1.trim.pdf
│   │   ├── ordered.1.2.removed
│   │   ├── ordered.1.2.trim.pdf
│   │   ├── ordered.1.3...
├── likelihoods.summary
├── recombination.summary
├── trim.summary
```
And `5_OrderMarkers` will look the same, minus the trimming parts.